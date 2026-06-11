# Research: sources/bpf-next/arch/mips/kernel/mips-r2-to-r6-emul.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mips-r2-to-r6-emul.c`
Purpose: user-space reserved-instruction emulator that implements removed MIPS R2/R5 instructions on R6 systems, with optional debugfs statistics.

Key symbols/configuration: boot flag `mipsr2emu`, fast delay-slot helper `mipsr6_emul()`, decoder tables `spec_op_table`/`spec2_op_table`, main dispatcher `mipsr2_decoder()`, many per-instruction emulation helpers, and debugfs stats under `CONFIG_DEBUG_FS`.

Dependencies/integration: depends on instruction decode macros, branch helpers, FPU emulator, user memory access with exception tables, LL/SC hardware capability (`cpu_has_rw_llb`), and trap delivery (`SIGILL`, `SIGEMT`, `SIGSEGV`, `SIGBUS`, `SIGFPE`, `SIGKILL`).

Risks/study notes: this is ABI-critical and security-sensitive because it emulates user instructions directly from trap context. LL/SC emulation is explicitly refused without LLB-preservation hardware. The looped `MIPS_R2_EMUL_TOTAL_PASS` design tries to amortize trap cost by emulating multiple consecutive instructions before returning to user mode.
