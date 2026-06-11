# Research: sources/bpf-next/arch/arm/probes/decode-arm.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/probes/decode-arm.c`
Purpose: ARM-mode instruction decoder for probes, mapping 32-bit ARM opcodes to simulate/emulate/reject actions.

Important symbols/configuration: simulation helpers `simulate_bbl`, `simulate_blx1`, `simulate_blx2bx`, `simulate_mrs`, `simulate_mov_ipsp`; large decode tables such as `arm_1111_table`, `arm_cccc_000x_table`, and top-level `probes_decode_arm_table`; entry point `arm_probes_decode_insn()`.

Dependencies: `decode.h`/`decode-arm.h` macros and types (`DECODE_*`, `union decode_item`, `arch_probes_insn`, `decode_action`, checker arrays), plus `pt_regs` and ARM CPSR bits.

Integration role: classifies each ARM instruction into supported emulation, lightweight simulation, or outright rejection so kprobes/uprobes can safely single-step instrumented instructions without hardware single-step support.

Risks: correctness depends on the mask/match table ordering; the file explicitly warns not to reorder tests. Many instructions are intentionally rejected rather than emulated, especially mode/control/coproc cases. PC-relative and CPSR-affecting cases are delicate and encoded with custom checker constraints.

Study notes: read the comments on simulation vs emulation first. Then inspect `probes_decode_arm_table[]`: it is effectively a hand-built decode tree from broad opcode classes down to specific instruction forms.
