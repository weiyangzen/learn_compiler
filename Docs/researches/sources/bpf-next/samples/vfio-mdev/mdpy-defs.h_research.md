# Research: sources/bpf-next/samples/vfio-mdev/mdpy-defs.h

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/vfio-mdev/mdpy-defs.h`
- Purpose / key symbols: shared ABI constants for the `mdpy` mediated display device, including PCI IDs and vendor-capability/config-space offsets for framebuffer format, width, and height.
- Dependencies / integration / risks / study notes: integrates directly into `mdpy-fb.c` and any producer implementing the same virtual device spec; study note is that these offsets form the guest/driver contract for discovering framebuffer geometry.
