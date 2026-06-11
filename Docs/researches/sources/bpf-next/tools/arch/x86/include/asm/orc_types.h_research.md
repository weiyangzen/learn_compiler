# Research: sources/bpf-next/tools/arch/x86/include/asm/orc_types.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/orc_types.h`
- Declares ORC unwinder register/type enums and the packed `struct orc_entry` format: stack/base offsets plus compact bitfields for `sp_reg`, `bp_reg`, `type`, and `signal`.
- Depends on `linux/types.h`, `linux/compiler.h`, and `asm/byteorder.h` for bitfield ordering. Integration role is preserving the on-disk/in-memory ORC metadata shape. Risk is ABI sensitivity: the struct is packed and endian-conditional, so field order and widths must remain exact.
