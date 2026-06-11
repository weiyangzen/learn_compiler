# Research: sources/bpf-next/arch/arm64/include/asm/debug-monitors.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/debug-monitors.h`
Purpose: arch debug monitor definitions for breakpoints, single-step, BRK encodings, and user/kernel stepping control. Key symbols: `DBG_ESR_EVT_*`, `BREAK_INSTR_SIZE`, `BRK64_OPCODE_*`, stepping APIs like `kernel_enable_single_step()` and `try_handle_aarch32_break()`. Depends on BRK immediate assignments, ESR decoding, instruction-size constants, and ptrace/task types; integrates with kgdb, kprobes/uprobes, hw breakpoints, and ptrace stepping. Risks/study: AArch64 and compat AArch32 trap encodings coexist here.
