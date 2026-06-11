# Research: sources/bpf-next/drivers/scsi/Makefile

Source group: `group-003168-0f698b9c9096`
Grouped report: `Docs/researches/groups/group-003168-0f698b9c9096_research.md`

## `sources/bpf-next/drivers/scsi/Makefile`

Purpose: kbuild manifest for `drivers/scsi`, controlling object composition, link order, conditional subdirectories, generated files, and a few per-object compiler flags.

Important symbols/configuration:
- Core ordering rule is explicit: SCSI core first, then HBA drivers, then peripheral drivers.
- Relevant mapping: `obj-$(CONFIG_SCSI_BUSLOGIC) += BusLogic.o`; there is no separate `FlashPoint.o`, implying FlashPoint code is compiled into `BusLogic.o`/its compilation unit.
- Core object aggregation: `scsi_mod-y += scsi.o hosts.o scsi_ioctl.o ...`; optional pieces keyed off `CONFIG_SCSI_CONSTANTS`, `CONFIG_SCSI_DMA`, `CONFIG_SCSI_PROC_FS`, etc.
- Generated source: `scsi_devinfo_tbl.c` is built from `include/scsi/scsi_devinfo.h` via `sed`.
- Legacy/generated script hooks: optional firmware generation for `53c700_*` headers.

Dependencies/integration role:
- Mirrors `Kconfig` symbols into actual link products.
- Ensures transport attribute objects initialize before drivers in non-modular builds.
- Includes many shared-object patterns (`esp_scsi.o`, `53c700.o`, `libiscsi.o`) showing how multiple drivers layer over common transport/controller code.

Risks:
- FlashPoint’s inclusion is indirect; understanding final linkage requires inspecting `BusLogic` build composition elsewhere.
- Ordering comments indicate initialization dependencies that could break if refactored casually.
- Generated-file rules (`scsi_devinfo_tbl.c`, optional `53c700_*`) add build-time behavior beyond simple object lists.

Study notes:
- Use this file to answer “what builds when symbol X is enabled,” not behavior questions.
- For FlashPoint specifically, the key fact is negative: enabling `CONFIG_SCSI_FLASHPOINT` does not add a standalone object here, so its gating happens inside the BusLogic compilation path.
- The `obj-*` list is also a quick map of reusable SCSI support libraries versus standalone drivers.
