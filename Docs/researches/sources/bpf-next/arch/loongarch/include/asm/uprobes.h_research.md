# Research: sources/bpf-next/arch/loongarch/include/asm/uprobes.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/uprobes.h`
- Purpose/keys: LoongArch uprobes ABI: opcode type, breakpoint instructions, XOL sizing, `arch_uprobe` storage, per-task saved trap state, and optional handlers.
- Deps/role: bridges generic uprobes to LoongArch break encodings and instruction emulation.
- Risks/notes: `MAX_UINSN_BYTES 8` shows two-instruction probe handling; simulation vs XOL correctness depends on decoder elsewhere.
