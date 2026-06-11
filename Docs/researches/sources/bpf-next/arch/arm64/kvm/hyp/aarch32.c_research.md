# Research: sources/bpf-next/arch/arm64/kvm/hyp/aarch32.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/aarch32.c`
- Purpose: 32-bit guest instruction-condition checking and PC/ITSTATE advancement for emulated/trapped instructions.
- Important symbols/config:
  `cc_map[]`, `kvm_condition_valid32()`, `kvm_adjust_itstate()`, `kvm_skip_instr32()`.
- Dependencies/integration:
  used by generic skip/condition helpers in hyp code when emulating AArch32 guests.
  interprets ESR class, CPSR condition bits, Thumb IT state, and instruction length.
- Risks:
  AArch32 Thumb ITSTATE handling is easy to get wrong; bad advancement can desynchronize control flow after emulation.
- Study notes:
  this is small but architecture-dense; the ITSTATE comments are the main guide to why the bit twiddling exists.
