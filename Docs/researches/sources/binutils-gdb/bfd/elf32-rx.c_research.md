# Research: sources/binutils-gdb/bfd/elf32-rx.c

Source group: `group-000114-545d6aca30bd`
Grouped report: `Docs/researches/groups/group-000114-545d6aca30bd_research.md`

## `sources/binutils-gdb/bfd/elf32-rx.c`
Purpose: Large RX ELF backend covering relocation semantics, expression relocs, PID-mode safety diagnostics, aggressive linker relaxation, endianness-specific section I/O quirks, ELF flag merging, and RX vector-table helper logic.

Important symbols/configuration:
- Relocation tables:
  - `rx_elf_howto_table[]` spans standard relocs, older Red Hat internal relocs (`R_RX_RH_*`), relaxation markers, stack/expression relocs, and extra internal compact encodings (`R_RX_RH_ABS5p*`, `R_RX_RH_UIMM4p8`, `R_RX_RH_UNEG4p8`).
  - `rx_reloc_map[]` maps generic BFD reloc types to RX ELF reloc IDs.
- Complex relocation state:
  - `rx_stack[]`, `rx_stack_top`, `RX_STACK_PUSH`, `RX_STACK_POP`.
  - Helper symbol lookups: `get_gp`, `get_romstart`, `get_ramstart`, plus `get_symbol_value_maybe`.
- Final relocation:
  - `rx_elf_relocate_section()` handles symbol resolution, PID-mode absolute-reloc warnings, legacy/Red-Hat reloc support, byte-order-sensitive emission, table-entry symbol rewriting, GP-relative relocs, and expression relocs.
  - `UNSAFE_FOR_PID` warns about absolute references in read-only sections under `E_FLAG_RX_PID`, except for a small whitelist and subtract-based cases.
- Relaxation:
  - `next_smaller_reloc()` defines shrink progression.
  - `elf32_rx_relax_delete_bytes()` updates bytes/relocs/symbols after shrink.
  - `rx_offset_for_reloc()` interprets complex reloc chains for relax decisions.
  - `elf32_rx_relax_section()` is the main relaxer; it shortens displacements, immediates, branches, synthetic conditional branches, and special `MOV` forms, while respecting alignment markers.
  - `elf32_rx_relax_section_wrapper()` disables `DIR3U_PCREL` relaxation until a final branch-only pass.
- Endianness and file-layout special cases:
  - `rx_get_section_contents()` and `rx_set_section_contents()` swap 32-bit words for big-endian final executables’ code sections to match Renesas tools.
  - `rx_final_link()` pads big-endian code sections to 4-byte multiples.
  - `rx_elf_object_p()` reconstructs program-header VMAs/LMAs and blocks automatic use of the non-swapping BE meta-target.
  - `elf32_rx_modify_headers()` optionally rewrites PT_LOAD `p_vaddr`/`p_paddr` according to `ignore_lma`.
- ELF flag handling:
  - `bfd_elf32_rx_set_target_flags()` sets `no_warn_mismatch` and `ignore_lma`.
  - `describe_flags()` / `rx_elf_merge_private_bfd_data()` interpret and merge DSP/PID/ABI/string-instruction/double-width flags.
- Vector table support:
  - `rx_check_directives()` / `rx_table_find()` mark `$tablestart$...`, `$tableend$...`, `$tableentry$...` sections `SEC_KEEP` before GC.
  - `rx_additional_link_map_text()` with `rx_table_map()` emits human-readable RX vector table mapping to the link map.

Dependencies:
- BFD/ELF internals, `elf/rx.h`, and the local declaration header `elf32-rx.h`.
- Uses linker-script/symbol naming conventions: `__gp`, `_start`, `__datastart`, `$tablestart$...`, `$tableentry$...`.
- Multiple target variants are emitted via repeated `#include "elf32-target.h"` with different macro sets:
  - `elf32-rx-be`
  - `elf32-rx-be-ns`
  - `elf32-rx-le`
  - `elf32-rx-linux`

Integration role:
- This is the primary architecture backend for RX ELF linking and object I/O.
- It combines backend policy, relocation semantics, linker optimization, format quirks, and mapfile enrichment in one unit.
- The repeated target generation pattern shows how one implementation supports several ABI/endianness personalities.

Risks:
- Very stateful backend: global caches, global expression stack, static “saw_be” scanner state, and many link-pass assumptions.
- Relaxation is exceptionally complex and instruction-format-sensitive; small mistakes can desynchronize opcodes, relocation records, and symbol addresses.
- Big-endian code-section swapping is nonstandard and easy to break if section flags are wrong; this is why special-section defaults matter.
- PID safety is warning-based, not a hard rejection.
- Table-entry rewriting relies on exact special symbol naming and word alignment.

Study notes:
- Read in layers:
  1. relocation tables and `rx_elf_relocate_section()`
  2. relaxation helpers and `elf32_rx_relax_section()`
  3. endianness I/O hooks
  4. table-symbol/mapfile support
- The file mirrors RL78 in some patterns but is broader and more target-format-sensitive.
- The repeated `elf32-target.h` inclusions are a key structural pattern: one backend source instantiates multiple BFD targets.
