# Research: sources/binutils-gdb/gdb/nds32-tdep.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nds32-tdep.c`
Purpose: the main NDS32 GDB architecture implementation: register naming/aliasing, prologue/epilogue analysis, frame unwinding, ABI argument/return handling, longjmp support, target-description validation, register groups, and gdbarch registration. Important symbols: large register name/alias tables; `nds32_analyze_prologue` / `nds32_analyze_epilogue`; frame caches and unwinders; `nds32_push_dummy_call`, `nds32_return_value`; `nds32_validate_tdesc_p` and `nds32_gdbarch_init`; generated `features/nds32.c` provides default tdesc content. Dependencies: instruction-decoding macros from `opcode/nds32.h`/`elf/nds32.h`, GDB frame/regcache/tdesc infrastructure, and ABI flags such as `E_NDS_ABI_AABI` / `E_NDS_ABI_V2FP_PLUS`. Risks/study notes: unwind logic is heuristic instruction-pattern matching, not full decoding; endianness and FPU-ABI branches materially change argument/return behavior; pseudo-FSR support depends on whether the tdesc lists single-precision regs explicitly.
