# Research: sources/binutils-gdb/bfd/aout-ns32k.c

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/aout-ns32k.c`
- Purpose: ns32k-specific a.out backend with nonstandard relocation semantics for immediate, displacement, and ordinary two’s-complement encodings.
- Important symbols: `MY(howto_table)` defines 18 relocation variants; `ns32k_aout_reloc_howto` decodes packed relocation fields; `ns32k_aout_put_reloc`, `MY_swap_std_reloc_in`, and `_out` implement a.out relocation I/O; `bfd_reloc_type_lookup` and `bfd_reloc_name_lookup` expose relocation lookup; `_bfd_ns32k_relocate_contents` dispatches to special immediate/displacement encoders.
- Dependencies: includes `libaout.h`, `aoutx.h`, `ns32k.h`, and relies on helper functions like `_bfd_ns32k_reloc_imm`, `_bfd_ns32k_reloc_disp`, `_bfd_ns32k_get_immediate`, `_bfd_ns32k_put_displacement`; uses generic a.out support via macro specialization.
- Integration role: teaches BFD/linkers how to read, write, canonicalize, and apply ns32k relocation records whose storage format differs materially from standard a.out relocations.
- Risks: relocation encoding is unusual and tightly packed into bitfields, so off-by-one or byte-order mistakes are easy; the code assumes standard reloc entry size and asserts no extended relocs; invalid relocation type/length combinations return `NULL` or wrong-format behavior.
- Study notes: the introductory comment is important context; understanding ns32k requires separating relocation meaning from operand storage encoding.
