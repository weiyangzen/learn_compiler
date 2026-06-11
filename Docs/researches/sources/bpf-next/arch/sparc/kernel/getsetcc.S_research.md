# Research: sources/bpf-next/arch/sparc/kernel/getsetcc.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/getsetcc.S`
Purpose: tiny SPARC64 helpers for reading/writing ICC condition codes in saved trap state. Important symbols: `getcc`, `setcc`, `PT_V9_TSTATE`, `PT_V9_G1`, `TSTATE_ICC`. Dependencies: `pt_regs` v9 layout. Integration role: used by software-trap support or ptrace-like paths that need to expose/update condition codes without touching unrelated `tstate` bits. Risks/study notes: `setcc` masks only ICC bits, which is the critical safety property.
