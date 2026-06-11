# Research: sources/bpf-next/arch/arm/include/asm/arm-cci.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/arm-cci.h`
Purpose: Small helper to report whether secure CCI access is plausibly available.

Important symbols/configuration: `platform_has_secure_cci_access()` returns `mcpm_is_available()` when `CONFIG_MCPM`, else `false`.

Dependencies/integration: Couples CCI secure-register assumptions to MCPM platform registration.

Risks/study notes: This is heuristic, not hardware detection; the comment explicitly says there is no reliable general detection path.
