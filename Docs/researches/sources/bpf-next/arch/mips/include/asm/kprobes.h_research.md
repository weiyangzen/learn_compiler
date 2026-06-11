# Research: sources/bpf-next/arch/mips/include/asm/kprobes.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/kprobes.h`
MIPS-specific Kprobes support layer. It aliases `union mips_instruction` as `kprobe_opcode_t`, defines cache-flush behavior for instruction slots, and provides MIPS-only bookkeeping structures such as `arch_specific_insn`, `prev_kprobe`, and `kprobe_ctlblk` for branch-delay emulation state. Dependencies include generic kprobes, ptrace/types, cache flush, `kdebug.h`, and MIPS instruction decoding headers; its integration role is to adapt generic probe insertion/removal/fault handling to MIPS execution semantics. Risks/study notes: delay slots and multi-word instruction handling (`MAX_INSN_SIZE 2`) are the main correctness hazards.
