# Research: sources/binutils-gdb/bfd/elf32-visium.c

Source group: `group-000120-c25f1910d236`
Grouped report: `Docs/researches/groups/group-000120-c25f1910d236_research.md`

## `sources/binutils-gdb/bfd/elf32-visium.c`
Implements a relatively small 32-bit ELF backend for Visium. Core responsibilities are relocation description, parity-aware instruction relocations, GC support for GNU vtable relocs, and private-flag/ABI merging.

Important symbols and mechanisms:
- `visium_elf_howto_table` defines absolute, PC-relative, split high/low/immediate relocations; several instruction relocs use `visium_elf_howto_parity_reloc`.
- `visium_parity_bit` computes the instruction parity bit over the lower 31 bits.
- `visium_elf_howto_parity_reloc` is the custom reloc path used when the generic howto engine is bypassed; it performs relocation and rewrites instruction parity.
- `visium_elf_relocate_section` uses `_bfd_final_link_relocate` for normal final links, then recomputes parity for instruction relocations.
- `visium_elf_merge_private_bfd_data` validates tune flags in `e_flags` and reports mismatches for `gr6`, `mcm`, and `mcm24`.
- `visium_elf_init_file_header` sets `EI_ABIVERSION = 1`.

Dependencies and integration role:
- Relies on `elf/visium.h` for relocation IDs and flag bits.
- Uses generic ELF GC helpers for GNU vtable metadata.
- Integrates via standard BFD backend hooks, without dynamic linker machinery.

Risks and study notes:
- Instruction parity is architecturally significant; any new relocation path must remember to recompute bit 31 or emitted code becomes invalid.
- The special reloc function exists mainly for cross-format output (`--oformat srec`); final ELF linking uses generic relocation plus a parity post-pass.
- Flag merging warns but does not reconcile incompatible tuning modes; mixed-architecture inputs can still continue after diagnostics.
