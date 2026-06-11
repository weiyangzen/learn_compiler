# Research: sources/bpf-next/arch/arm/probes/kprobes/actions-arm.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/actions-arm.c`
- Purpose: ARM-state instruction handlers used after decode, mixing full simulation for control-flow-sensitive cases with inline-assembly emulation for safe direct execution.
- Important symbols: `emulate_ldrdstrd()`, `emulate_ldr()`, `emulate_str()`, several register-shuffling emulators, `kprobes_arm_actions[]`, `kprobes_arm_checkers[]`.
- Dependencies: `decode-arm.h` for action enums/decoders, `decode.h` helpers like `load_write_pc()`, `alu_write_pc()`, `str_pc_offset`, and common checker arrays from `checkers-arm.c`.
- Integration role: `kprobes_arm_actions[]` is the ARM dispatch table consumed by `arch_prepare_kprobe()` through `arm_probes_decode_insn`; most handlers assume the decoder has already rewritten operand registers into fixed positions.
- Risks: PC/SP special cases are numerous; CPSR handling restores only `APSR_MASK` bits after emulation; writeback correctness depends on `is_writeback(insn)` and the decoder’s register remapping.
- Study notes: the `BLX(reg)` macro hides pre-ARMv6 fallback control transfer; action `PROBES_LDMSTM` is special because it delegates to `kprobe_decode_ldmstm()` instead of a direct handler.
