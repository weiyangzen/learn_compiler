# Research: sources/bpf-next/arch/s390/include/asm/jump_label.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/jump_label.h`
s390 static key implementation using 6-byte `brcl` instructions and a packed `__jump_table` entry format. `arch_static_branch()` emits a `brcl 0,label` NOP-like form, while `arch_static_branch_jump()` emits `brcl 15,label` to take the branch by default; key operand constraints vary across Clang and GCC versions. Integration is with generic jump-label patching; risk lies in compiler constraint subtleties and strict dependence on the exact instruction encoding/size.
