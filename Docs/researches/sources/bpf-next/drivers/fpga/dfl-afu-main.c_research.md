# Research: sources/bpf-next/drivers/fpga/dfl-afu-main.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-afu-main.c`
- Purpose: main DFL AFU character device and feature driver, handling port reset, feature sysfs, MMIO region exposure, DMA map/unmap ioctls, and feature subdriver dispatch.
- Important symbols: `__afu_port_disable()` / `__afu_port_enable()` manage soft-reset with `disable_count`; `afu_ioctl()` handles API version, region info, DMA map/unmap, then delegates unknown commands to feature ops; `afu_mmap()` maps approved MMIO regions noncached.
- Dependencies/integration: depends on helpers from `dfl-afu-region.c`, `dfl-afu-dma-region.c`, and subfeatures from error/STP/UINT tables; registers `dfl_fpga_port_ops` so bridge code can toggle ports.
- Risks: port reset is allowed even during DMA/PR and relies on recoverability guarantees in comments; `afu_release()` resets the port and destroys DMA regions once the last fd closes, so user-visible lifetime is bound to file ownership.
- Study notes: sysfs groups are split into header, AFU GUID, and errors; some attributes are revision-gated (`userclk_*` only for port revision 0).
