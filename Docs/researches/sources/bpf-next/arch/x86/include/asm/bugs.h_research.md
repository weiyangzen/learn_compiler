# Research: sources/bpf-next/arch/x86/include/asm/bugs.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/bugs.h`
- Purpose: declarations for CPU bug handling helpers.
- Important symbols: `ppro_with_ram_bug()` on Intel 32-bit builds, `cpu_bugs_smt_update()`.
- Dependencies/integration: tied to processor/SMT mitigation code.
- Risks/study notes: almost entirely config-gated stubs.
