# Research: sources/bpf-next/arch/arm/probes/kprobes/actions-thumb.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/actions-thumb.c`
- Purpose: Thumb-16 and Thumb-32 probe handlers and custom decoders.
- Important symbols: T32 handlers like `t32_simulate_branch()`, `t32_emulate_ldrstr()`, `t32_decode_ldmstm()`; T16 handlers like `t16_decode_it()`, `t16_decode_hiregs()`, `t16_decode_push()`, `t16_decode_pop()`; dispatch arrays `kprobes_t16_actions[]`, `kprobes_t32_actions[]`; checker arrays `kprobes_t16_checkers[]`, `kprobes_t32_checkers[]`.
- Dependencies: `decode-thumb.h`, common `kprobe_decode_ldmstm()`, `bx_write_pc()`, condition check table, and Thumb stack checkers.
- Integration role: Thumb backend used by `arch_prepare_kprobe()` when `CONFIG_THUMB2_KERNEL` is set; custom decoders sometimes synthesize replacement instructions directly into `asi->insn`.
- Risks: mixed-width encoding handling is error-prone; many handlers rely on exact PC bias/alignment rules (`ARM_pc`, `& ~3`, `+2`); IT block handling is special-cased and easy to regress.
- Study notes: `t16_decode_push/pop` translate compact Thumb forms into T32 LDM/STM encodings for execution from a slot; `t32_decode_ldmstm()` repairs halfword ordering after using the ARM-side common decoder.
