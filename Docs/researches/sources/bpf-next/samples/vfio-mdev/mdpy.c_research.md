# Research: sources/bpf-next/samples/vfio-mdev/mdpy.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfio-mdev/mdpy.c`
- Purpose: sample VFIO mediated PCI display device. It exposes a fake PCI config space plus a framebuffer-backed BAR and a separate VFIO graphics plane region for userspace consumers.
- Important symbols: `mdpy_types[]` defines three display profiles (`vga`, `xga`, `hd`) with DRM pixel format/geometry; `struct mdev_state` stores VFIO device state, config image, framebuffer, and type metadata; `mdpy_create_config_space()` synthesizes PCI identity/BAR/capability data; `mdpy_ioctl()` implements `VFIO_DEVICE_GET_INFO`, IRQ info, graphics plane query, and reset.
- Dependencies/integration: tightly coupled to Linux `mdev`, `vfio`, `vfio_iommufd_emulated_*`, PCI config constants, and DRM fourcc definitions. Module init registers an `mdev_driver`, a synthetic parent `device`, and mdev types under sysfs; `.mmap` maps `vmalloc_user()` framebuffer pages to userspace.
- Risks/study notes: `mdev_access()` writes framebuffer memory with `memcpy(mdev_state->memblk, buf, count)` after offset adjustment but without adding `pos`, so nonzero-offset writes appear wrong; reads do the same. `handle_pci_cfg_write()` only handles BAR0 probing/addressing. IRQs are reported as absent. Study VFIO region layout here: config space at offset 0, BAR/display memory at `PAGE_SIZE`, extra graphics plane index `16`.
