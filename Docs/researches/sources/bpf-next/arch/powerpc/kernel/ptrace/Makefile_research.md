# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/Makefile

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/Makefile`
Purpose: build composition for PowerPC ptrace/regset support.

Important symbols/configuration: always builds `ptrace.o`, `ptrace-view.o`, `ptrace-fpu.o`; conditionally selects compat, VSX, Altivec, SPE, TM, and advanced debug implementations. Fallback objects `ptrace-novsx.o` and `ptrace-noadv.o` supply stubs/alternate behavior when features are disabled. `CFLAGS_ptrace-view.o` injects `UTS_MACHINE`.

Dependencies/integration: maps kernel config to which ptrace backends define shared symbols declared in `ptrace-decl.h`.

Risks: symbol-provider split means config mismatches can cause duplicate or missing implementations if edited incorrectly.

Study notes: this Makefile is the dispatch table for the ptrace subtree; read it before interpreting conditional declarations in `ptrace-decl.h`.
