# Research: sources/binutils-gdb/bfd/reloc16.c

Source group: `group-000147-3ccb8b80ad8b`
Grouped report: `Docs/researches/groups/group-000147-3ccb8b80ad8b_research.md`

## `sources/binutils-gdb/bfd/reloc16.c`
- Purpose: legacy 8/16-bit COFF relocation/relaxation support, used specifically by old COFF back ends such as `coff-z8k`. It implements value resolution, section shrinking support, and a custom relocated-section copy/relax path.
- Important symbols: `bfd_coff_reloc16_get_value`, `bfd_perform_slip`, `bfd_coff_reloc16_relax_section`, `bfd_coff_reloc16_get_relocated_section_contents`.
- Dependencies: generic BFD/linker APIs plus COFF internals from `coff/internal.h` and `libcoff.h`; external target hooks `bfd_coff_reloc16_estimate` and `bfd_coff_reloc16_extra_cases`; symbol access via `_bfd_generic_link_get_symbols`; undefined lookup via `bfd_wrapped_link_hash_lookup`.
- Integration role: this is not a generic relocation engine; it is an old specialized linker-side relaxer/rewriter layered on top of canonical BFD relocs for certain COFF ports. When output is relocatable it defers to `bfd_generic_get_relocated_section_contents`; otherwise it performs copy-and-relax output emission itself.
- Notable behavior: `bfd_coff_reloc16_get_value` resolves undefined/common/weak symbols from the global link hash and includes reloc addends. `bfd_perform_slip` rewrites later symbol values after shrinkage, and updates attached generic link hash entries. `bfd_coff_reloc16_relax_section` performs multiple intra-section estimation passes using a `shrinks` array, but only within one invocation.
- Risks/quirks: the file itself says it should be rewritten for the newer COFF linker; relaxation is intentionally single-shot at section granularity and cannot participate in generic repeated link-wide relaxation; correctness depends on external machine-specific helpers; several error paths treat malformed reloc addresses as out-of-range; symbol/hash synchronization in `bfd_perform_slip` assumes `udata.p` points to a compatible `generic_link_hash_entry`.
- Study notes: this file is best read as compatibility infrastructure rather than modern BFD design. The central idea is “estimate shrink per reloc, accumulate all prior shrink, then rewrite output while skipping removed bytes.” The comments explain why the `shrinks` array exists and why repeated global relax passes are unsafe here.
