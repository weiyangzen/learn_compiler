# Research: sources/bpf-next/arch/arm/Kconfig

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/Kconfig`
- Purpose: top-level ARM architecture Kconfig. It establishes default capabilities, CPU/platform menus, boot/ABI knobs, memory layout, errata workarounds, and feature exposure for the rest of `arch/arm`.
- Important symbols/config: `config ARM` is the anchor and bulk-selects many generic kernel capabilities; notable high-impact knobs are `ARM_HAS_GROUP_RELOCS`, `ARM_PATCH_PHYS_VIRT`, `PHYS_OFFSET`, `ARCH_MULTIPLATFORM`, `PAGE_OFFSET`, `ARM_PAN`, `SMP`, `THUMB2_KERNEL`, `AEABI`/`OABI_COMPAT`, `XIP_KERNEL`, `AUTO_ZRELADDR`, `USE_OF`, `ATAGS`, `EFI`, and many `ARM_ERRATA_*`.
- Dependencies/integration: pulls in platform Kconfigs, `arch/arm/mm/Kconfig`, `arch/arm/common/Kconfig`, power/cpufreq/cpuidle Kconfigs, and gates build/link behavior later used by `arch/arm/Makefile` and the compressed boot path.
- Risks/study notes: `select`-heavy architecture Kconfig makes dependency flow non-local; several boot options are mutually constraining (`XIP_KERNEL`, `ARM_APPENDED_DTB`, `AUTO_ZRELADDR`, `ARM_PATCH_PHYS_VIRT`, `ARCH_MULTIPLATFORM`); errata toggles are platform- and security-relevant, and many only work on non-multiplatform kernels.
