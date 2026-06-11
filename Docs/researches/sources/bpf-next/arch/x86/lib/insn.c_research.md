# Research: sources/bpf-next/arch/x86/lib/insn.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/insn.c`
Core x86 instruction decoder that incrementally parses emulate prefixes, legacy prefixes, REX/REX2/VEX/XOP/EVEX prefixes, opcode bytes, ModRM, SIB, displacement, immediates, and final length into `struct insn`. Key entry points are `insn_init()`, `insn_get_prefixes()`, `insn_get_opcode()`, `insn_get_modrm()`, `insn_rip_relative()`, `insn_get_sib()`, `insn_get_displacement()`, `insn_get_immediate()`, `insn_get_length()`, and `insn_decode()`. Dependencies are heavily table-driven through `inat`, plus emulate-prefix definitions for Xen/KVM. Study notes: prefix handling is the hardest part, especially address/operand-size toggles and VEX/REX2 disambiguation; this file is the mechanical decoder that `insn-eval.c` builds on.
