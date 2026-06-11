# Research: sources/bpf-next/drivers/xen/gntdev-dmabuf.h

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/gntdev-dmabuf.h`
Purpose: narrow header for the dma-buf extension API exposed from `gntdev-dmabuf.c`.

Important symbols/configuration:
- Declares `gntdev_dmabuf_init/fini`.
- Declares four ioctl helpers for export-from-refs, export-wait-released, import-to-refs, and import-release.

Dependencies:
- Depends on Xen userspace ABI types from `<xen/gntdev.h>` and forward declarations from `gntdev-common.h`.

Integration role:
- Optional extension included by `gntdev.c` under `CONFIG_XEN_GNTDEV_DMABUF`.

Risks:
- Minimal header; correctness depends entirely on paired implementation and compile-time config.

Study notes:
- Useful as a map of the extra ioctl surface without reading the whole implementation.
