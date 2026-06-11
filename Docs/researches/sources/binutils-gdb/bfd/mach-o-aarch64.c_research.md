# Research: sources/binutils-gdb/bfd/mach-o-aarch64.c

Source group: `group-000141-bd653653d698`
Grouped report: `Docs/researches/groups/group-000141-bd653653d698_research.md`

## `sources/binutils-gdb/bfd/mach-o-aarch64.c`
- Purpose: Mach-O ARM64/AArch64 target glue for BFD, defining object/core probes, output-object initialization, and ARM64 Mach-O relocation decoding.
- Important symbols/configuration: probe/build hooks `bfd_mach_o_arm64_object_p`, `bfd_mach_o_arm64_core_p`, `bfd_mach_o_arm64_mkobject`; `arm64_howto_table[]` maps BFD reloc codes to Mach-O relocation semantics; `bfd_mach_o_arm64_canonicalize_one_reloc` translates raw Mach-O reloc records into `arelent` + `howto`; lookup helpers `bfd_mach_o_arm64_bfd_reloc_type_lookup` / `_name_lookup`; target constants at bottom set string `"mach-o-arm64"`, arch `bfd_arch_aarch64`, page size `4096`, little-endian.
- Dependencies: generic Mach-O layer (`mach-o.h`, `mach-o-target.c`), ARM64 Mach-O constants from `mach-o/arm64.h`, BFD relocation HOWTO machinery, `bfd_mach_o_header_p`, `bfd_mach_o_mkobject_init`, and generic non-scattered relocation canonicalization helpers.
- Integration role: supplies ARM64-specific relocation semantics to the reusable Mach-O target template. Link-time hooks otherwise come from generic linker code via `mach-o-target.c`.
- Risks: relocation support is decode-only here because `bfd_mach_o_swap_reloc_out` is `NULL`; only non-scattered relocs are accepted; validation is strict on `(r_length, r_pcrel, r_type)` combinations, so unsupported but real-world variants will hard-fail canonicalization.
- Study notes: compare `arm64_howto_table` indices with switch cases in `bfd_mach_o_arm64_canonicalize_one_reloc`; this file is mostly a thin mapping layer, not a full linker backend.
