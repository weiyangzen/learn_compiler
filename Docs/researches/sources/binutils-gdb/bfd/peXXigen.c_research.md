# Research: sources/binutils-gdb/bfd/peXXigen.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/peXXigen.c`
- Purpose: generic PE/PEI backend core for BFD. It handles byte-swapping between on-disk PE/COFF structures and BFD internals, emits headers/sections/directories, prints PE-specific diagnostics, rewrites private metadata during copy, and performs final-link fixups for import/TLS/load-config/resource data.
- Important symbols/configuration: template-style `COFF_WITH_XX` plus arch-specific `COFF_WITH_pe*` branches choose headers and PE32 vs PE32+ layout (`AOUTSZ`, `PEAOUTHDR`). Main entry points include `_bfd_XXi_swap_sym_*`, `_bfd_XXi_swap_aux_*`, `_bfd_XXi_swap_aouthdr_*`, `_bfd_XXi_swap_scnhdr_out`, `_bfd_XX_print_private_bfd_data_common`, `_bfd_XX_bfd_copy_private_bfd_data_common`, `_bfd_XXi_final_link_postscript`.
- Dependencies: heavily tied to `bfd`, COFF internals, `coff/pe.h`, `libcoff.h`, `libpei.h`, and arch headers like `coff/x86_64.h` or `coff/aarch64.h`. Most field access goes through `H_GET_*`, `H_PUT_*`, `GET_*`, `PUT_*` macros, so ABI correctness depends on those macro families.
- Integration role: this is the shared PE implementation that the per-architecture `pei-*` wrappers inherit indirectly through their `coff-*.c` includes. It also hooks into linker state via `coff_link_hash_lookup`, `bfd_link_*`, `bfd_sections_find_if`, and section-private `pei_section_data`.
- Risks: large amount of in-place mutation during “swap out” paths, especially optional-header address rebasing; many PE32/PE32+ conditional paths; 32-bit truncation workarounds for symbol values; resource-table merge code is complex and still contains FIXMEs for loops/memory loss; multiple sanity guards exist, but this file is the main attack surface for malformed PE input.
- Study notes: follow it in layers: symbol/aux swaps, optional header/data-directory handling, section header policy, debug/resource printers, `.rsrc` merge machinery, then `_bfd_XXi_final_link_postscript` for the linker-populated directories.
