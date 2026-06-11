# Research: sources/bpf-next/arch/arm/probes/decode-thumb.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/probes/decode-thumb.c`
Purpose: Thumb/Thumb-2 instruction decoder for probes, covering both 16-bit and 32-bit encodings plus IT-block-aware single-step behavior.

Important symbols/configuration: many decode subtrees for T32/T16 opcode classes (`t32_table_*`, `t16_table_1011`), exported top-level tables `probes_decode_thumb32_table` and `probes_decode_thumb16_table`, IT-aware helpers `thumb_check_cc`, `thumb16_singlestep`, `thumb32_singlestep`, and decode entry points `thumb16_probes_decode_insn()` / `thumb32_probes_decode_insn()`.

Dependencies: `decode.h`, `decode-thumb.h`, module/kernel headers, and CPSR IT-state helpers/macros.

Integration role: enables safe probing of Thumb instructions by decoding them into simulation/emulation actions and by advancing IT state after single-stepping, which is specific to Thumb conditional execution.

Risks: Thumb decode space is dense and irregular; many instruction classes are rejected to avoid unsafe semantics. IT-block handling is subtle, and correctness depends on updating `regs->ARM_cpsr = it_advance(...)` after emulation.

Study notes: the file separates T32 and T16 clearly. Start from the two public tables, then examine `thumb*_probes_decode_insn()` to see how condition checking differs from ARM mode.
