# Research: sources/bpf-next/arch/mips/loongson64/cop2-ex.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/cop2-ex.c`
Purpose: installs a COP2 exception notifier implementing Loongson-specific unaligned memory/FPR/GPR load/store semantics and FPU enable-on-demand. `loongson_cu2_call()` handles `CU2_EXCEPTION`, `LWC2/SWC2/LDC2/SDC2` variants, touches thread FPU ownership, computes return EPC, and signals `SIGSEGV`/`SIGBUS` when appropriate. Integration role is ABI-sensitive instruction emulation; risk is high because it mixes exception recovery, instruction decode unions, and direct user access/fixup behavior.
