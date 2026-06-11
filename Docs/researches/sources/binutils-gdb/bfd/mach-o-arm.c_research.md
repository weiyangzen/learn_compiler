# Research: sources/binutils-gdb/bfd/mach-o-arm.c

Source group: `group-000141-bd653653d698`
Grouped report: `Docs/researches/groups/group-000141-bd653653d698_research.md`

## `sources/binutils-gdb/bfd/mach-o-arm.c`
- Purpose: Mach-O 32-bit ARM target backend, with ARM-specific object/core setup and substantially richer relocation canonicalization than ARM64 due to scattered relocs, pairs, sectdiff, and MOVW/MOVT encodings.
- Important symbols/configuration: `bfd_mach_o_arm_object_p`, `bfd_mach_o_arm_core_p`, `bfd_mach_o_arm_mkobject`; `arm_howto_table[]`; `bfd_mach_o_arm_canonicalize_one_reloc` handles both scattered and non-scattered relocations, including `PAIR`, `SECTDIFF`, `LOCAL_SECTDIFF`, `HALF`, `BR24`, and Thumb `BR22`; target string `"mach-o-arm"` with `bfd_arch_arm`.
- Dependencies: generic Mach-O helpers and ARM Mach-O constants from `mach-o/arm.h`; `bfd_mach_o_pre_canonicalize_one_reloc` does initial decoding; final target wiring comes from `mach-o-target.c`.
- Integration role: architecture-specific relocation interpreter for ARM Mach-O inputs while reusing generic Mach-O symbol, section, and linking hooks.
- Risks: relocation-pair handling depends on neighboring relocation ordering (`res[-1]`), so malformed input is hazardous and explicitly checked; error messages sometimes report `reloc.r_length` where type/context is the real problem; relocation-name lookup is unimplemented (`NULL`).
- Study notes: the key concept is paired relocation synthesis. `PAIR` relocs may rewrite the previous relocation’s addend/address, so understanding output requires reading the switch in execution order, not as independent cases.
