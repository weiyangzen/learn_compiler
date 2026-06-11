# Research: sources/bpf-next/drivers/edac/Kconfig

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/Kconfig`
- Purpose: top-level EDAC feature matrix. It defines the core `EDAC` subsystem gate plus per-platform/per-controller drivers, optional subsystem features, and a few helper booleans.
- Important configuration: `EDAC` depends on `HAS_IOMEM && EDAC_SUPPORT && RAS`; optional core features are `EDAC_DEBUG`, `EDAC_SCRUB`, `EDAC_ECS`, and `EDAC_MEM_REPAIR`. `EDAC_GHES` explicitly routes firmware-first GHES/APEI errors through EDAC and warns about racing hardware-native handlers.
- Integration role: every driver in this directory is enabled from here, with platform guards such as `PCI`, `X86_MCE_INTEL`, `ARM64`, `ARCH_*`, `ACPI`, `PCI_MMCONFIG`, and `COMPILE_TEST`.
- Risks: several options encode non-obvious build/runtime constraints, e.g. `EDAC_SKX/I10NM/IMH` vs `ACPI_NFIT`, `EDAC_MPC85XX` and `EDAC_ALTERA` forcing built-in-only `EDAC=y`, and GHES disabling hardware-driven mechanisms when firmware-first is active.
- Study notes: `EDAC_DECODE_MCE` is effectively an AMD-specific companion; Altera is split into a parent enable plus per-IP child options; newer feature flags (`SCRUB`, `ECS`, `MEM_REPAIR`) imply shared sysfs interfaces in the core.
