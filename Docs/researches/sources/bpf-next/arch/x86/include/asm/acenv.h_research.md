# Research: sources/bpf-next/arch/x86/include/asm/acenv.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/acenv.h`
- Purpose: x86 ACPICA environment hooks and small asm helpers.
- Important symbols/config: `ACPI_FLUSH_CPU_CACHE()` bypasses `wbinvd()` inside VMs, global-lock wrappers/macros, and 64/32 division and shift helper asm macros.
- Dependencies/integration: included by ACPICA integration code; depends on `cpu_feature_enabled()` and `wbinvd()`.
- Risks/study notes: the virtualization-aware cache-flush bypass is policy, not just mechanics; it assumes guest sleep-state transitions cannot endanger host cache coherence.
