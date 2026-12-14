# tailscale-armv7-small

Unofficial builds of [tailscale](https://github.com/tailscale/tailscale) for
small linux/armv7 devices (built for a home access point with about 190 MB of
RAM). Not affiliated with or endorsed by Tailscale Inc.

A scheduled workflow checks the latest tailscale release every day and, when
there is no release here for it yet, builds it with

```
GOOS=linux GOARCH=arm GOARM=7 CGO_ENABLED=0 ./build_dist.sh --extra-small --box -o tailscaled ./cmd/tailscaled
```

`--box` makes one multi-call binary: run it as `tailscale` (for example through
a symlink) to get the CLI. `--extra-small` leaves out optional features.

Each release has:

- `tailscaled.gz`: the binary, gzip-compressed
- `manifest.txt`: version and SHA-256 / size of `tailscaled.gz` and of the binary
- `manifest.sig`: ECDSA P-256 / SHA-256 signature of `manifest.txt`, made with the key whose public half is [`sign.pub`](sign.pub)
- `LICENSE.tailscale`: tailscale's license (BSD-3-Clause)

Verify before use:

```
openssl dgst -sha256 -verify sign.pub -signature manifest.sig manifest.txt
sha256sum tailscaled.gz   # must match sha256= in manifest.txt
```

The build scripts in this repository are under the BSD-3-Clause license, like
tailscale itself.
