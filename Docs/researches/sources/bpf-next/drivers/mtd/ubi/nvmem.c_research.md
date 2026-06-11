# Research: sources/bpf-next/drivers/mtd/ubi/nvmem.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/nvmem.c`
- Purpose: exposes eligible UBI volumes as Linux NVMEM providers when the volume device tree node contains an `nvmem-layout` child.
- Important symbols/configuration: `struct ubi_nvmem`, `ubi_nvmem_reg_read()`, `ubi_nvmem_add()`, `ubi_nvmem_remove()`, notifier `nvmem_notify()`. Provider config is read-only, root-only, byte-addressable, and sized as `usable_leb_size * size`.
- Dependencies: depends on kernel NVMEM provider API, UBI volume notifier API from `kapi.c`, and volume access via `ubi_open_volume()` / `ubi_close_volume()`. Read path uses `ubi_read()` across LEB boundaries.
- Integration role: this is an observer/adapter module layered on top of UBI notifications. It dynamically registers/unregisters NVMEM devices as UBI volumes are added, resized, or shut down.
- Risks: each read opens and closes the volume, so frequent NVMEM accesses pay open-path overhead and inherit any open-time constraints. `ubi_nvmem_remove()` linearly scans the global list. Pointer arithmetic on `void *val` relies on GNU C semantics as used in kernel code. The code assumes `ubi_read()` exists and matches the `ubi_leb_read()` style contract.
- Study notes: only volumes with firmware node data and explicit `nvmem-layout` opt in. Resize handling is implemented as remove-then-add on `UBI_VOLUME_RESIZED`.
