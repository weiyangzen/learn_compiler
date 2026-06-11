# Research: sources/bpf-next/drivers/bus/Makefile

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/Makefile`
- Purpose: build manifest for `drivers/bus`.
- Important symbols/config: `obj-$(CONFIG_...)` entries map Kconfig symbols to object files/subdirectories; unconditional `obj-y += mhi/` means the MHI subdir always participates and internally gates its objects.
- Dependencies/integration: ties directly to `drivers/bus/Kconfig`; `fsl-mc/` is built as a composite object directory when `CONFIG_FSL_MC_BUS=y`; some entries depend on `CONFIG_OF` or architecture symbols.
- Risks/study notes: useful for scoping compilation reach; if a symbol is enabled, this file shows the exact translation unit or subdir entered by Kbuild.
