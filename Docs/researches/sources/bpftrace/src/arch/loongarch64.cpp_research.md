# Research: sources/bpftrace/src/arch/loongarch64.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/loongarch64.cpp`
Purpose: LOONGARCH64 specialization. Important symbols: `asm_arch() = "loongarch"`, `__TARGET_ARCH_loongarch`, full `regs[N]` mapping plus `orig_a0`/`pc`, argument registers `r4`-`r11`, and stack/sp/return conventions. Dependencies/integration: supports register-based builtins and codegen targeting LoongArch kernels. Risks/study notes: watchpoint modes are empty, so related features may be unsupported by design; correctness is entirely table-driven.
