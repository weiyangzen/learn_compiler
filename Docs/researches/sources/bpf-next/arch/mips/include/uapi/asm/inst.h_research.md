# Research: sources/bpf-next/arch/mips/include/uapi/asm/inst.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/inst.h`
- Large UAPI instruction-decoding header defining opcode enums, minor-function enums, instruction-format structs, and unions for MIPS, microMIPS, MIPS16e, MSA, Loongson, and MXU encodings.
- Important symbols: `enum major_op` and many subordinate enums, format structs using `__BITFIELD_FIELD`, `union mips_instruction`, and `union mips16e_instruction`.
- Risks/study notes: this is binary-tooling critical for debuggers, emulators, kprobes/uprobes, and instruction decoders; every field width/order is ABI-sensitive and endianness-dependent.
