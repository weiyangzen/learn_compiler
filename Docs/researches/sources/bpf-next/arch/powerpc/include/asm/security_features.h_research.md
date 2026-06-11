# Research: sources/bpf-next/arch/powerpc/include/asm/security_features.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/security_features.h`
- Central bitfield namespace for PowerPC speculative-execution and cache-flush mitigation capabilities and requirements.
- Important state is global `powerpc_security_features`, `rfi_flush`, barrier setup functions, and the `SEC_FTR_*` bits covering L1D flush methods/requirements, speculation barriers, count-cache/link-stack handling, and default-on policy in `SEC_FTR_DEFAULT`.
- Integration role is system-wide mitigation coordination: early setup code, feature fixups, context-switch code, and reporting logic can all reason against one bitmask.
- Risks/study notes: this file mixes “hardware supports X” bits with “software must do Y” bits, so callers must distinguish capability vs required mitigation; `stf_barrier_type_get()` is only meaningful on Book3S 64.
