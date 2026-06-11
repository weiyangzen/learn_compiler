# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/internal.h

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/internal.h`
- Purpose: private interface for the x86 MCE subsystem, including severity enums, config/state structs, vendor hooks, feature-gated stubs, and common helpers/macros.
- Important symbols: `struct mca_config`, `struct mce_vendor_flags`, `struct mce_bank`, `struct mca_storm_desc`, `mca_msr_reg()`, `mce_cmp()`, and declarations for vendor-specific helpers and optional features.
- Dependencies/config: most declarations are wrapped by `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_ACPI_APEI`, `CONFIG_X86_MCELOG_LEGACY`, `CONFIG_X86_ANCIENT_MCE`.
- Integration role: central contract between `core.c`, vendor backends, thresholding, APEI, legacy mcelog, and injector code.
- Risks/study notes: `mca_msr_reg()` switches transparently to SMCA MSR ranges when `X86_FEATURE_SMCA` is enabled; many consumers rely on stubbed no-op versions when features are disabled, so behavior changes materially with Kconfig.
