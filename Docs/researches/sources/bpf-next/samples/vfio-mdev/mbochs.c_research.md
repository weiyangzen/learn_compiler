# Research: sources/bpf-next/samples/vfio-mdev/mbochs.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/vfio-mdev/mbochs.c`
- Purpose / key symbols: mediated VFIO PCI display device emulating enough of bochs/QEMU stdvga for guest DRM, with synthetic PCI config space, MMIO VBE registers, framebuffer BAR pages, optional EDID region, and dma-buf export of the current primary plane.
- Dependencies / integration / risks / study notes: depends on mdev/VFIO device ops, emulated iommufd helpers, page-backed framebuffer storage, DRM fourcc/plane conventions, DMA-BUF export, and VFIO gfx region/plane ioctls; integration role is substantial: it exposes guest-visible PCI/VFIO regions and host-visible dma-bufs from one backing store; visible risks include a likely offset bug in `mdev_access` where framebuffer accesses subtract `MBOCHS_MMIO_BAR_OFFSET` instead of `MBOCHS_MEMORY_BAR_OFFSET`, plus generally complex lifetime rules around dmabuf lists and page ownership that make this a powerful but nontrivial reference.
