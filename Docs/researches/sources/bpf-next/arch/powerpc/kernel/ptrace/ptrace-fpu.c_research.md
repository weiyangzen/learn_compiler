# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-fpu.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-fpu.c`
Purpose: legacy single-register FPR access helpers used by `PTRACE_PEEKUSR`/`POKEUSR`.

Important symbols/configuration: `ptrace_get_fpr()` and `ptrace_put_fpr()` handle one FPR or `FPSCR`; on PPC32 the passed index addresses 32-bit words, while PPC64 copies `long` chunks out of `TS_FPR()` storage. `CONFIG_PPC_FPU_REGS` gates real access vs zero/no-op behavior.

Dependencies/integration: called from `ptrace.c` and `ptrace32.c`; separate from bulk regset code.

Risks: relies on index arithmetic matching UAPI register numbering; comments note PPC32 word-based indexing, which is easy to misuse.

Study notes: this file exists because old ptrace register peeks do not use the newer regset path.
