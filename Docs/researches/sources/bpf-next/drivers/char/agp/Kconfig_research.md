# Research: sources/bpf-next/drivers/char/agp/Kconfig

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/Kconfig`
- Purpose: AGP/AGPGART configuration menu and chipset-specific option matrix.
- Important configuration: `CONFIG_AGP` top-level tristate with architecture/PCI dependencies; per-chipset options (`AGP_ALI`, `AGP_ATI`, `AGP_AMD`, `AGP_AMD64`, `AGP_INTEL`, etc.); `INTEL_GTT` is a hidden helper tristate selected by `AGP_INTEL`.
- Dependencies: AGP support is architecture-limited and often chipset-specific.
- Integration role: enables the AGP backend and chosen bridge drivers compiled by `drivers/char/agp/Makefile`.
- Risks: multiple bridge modules can coexist in config, but runtime probe is chipset-detected; `AGP_AMD64` has special dependency on `AMD_NB`.
- Study notes: this menu explains why the AGP subtree is split into a common backend plus many chipset modules.
