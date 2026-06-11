# Research: sources/binutils-gdb/bfd/elf32-bfin.c

Source group: `group-000102-7173ba152801`
Grouped report: `Docs/researches/groups/group-000102-7173ba152801_research.md`

## `sources/binutils-gdb/bfd/elf32-bfin.c`
Purpose: full BFD ELF backend for 32-bit Blackfin, implementing both the normal `elf32-bfin` target and the FDPIC variant `elf32-bfinfdpic`. It owns relocation application, relocation metadata lookup, dynamic section/GOT/PLT sizing, FDPIC-specific function descriptor handling, embedded relocation emission, ELF flag handling, and final target registration via two `#include "elf32-target.h"` passes.

Important symbols/configuration:
- Core reloc appliers: `bfin_bfd_reloc`, `bfin_pcrel24_reloc`, `bfin_imm16_reloc`, `bfin_byte4_reloc`, `bfin_final_link_relocate`.
- Reloc metadata: `bfin_howto_table`, `bfin_gnuext_howto_table`, `bfin_reloc_map`, plus lookup helpers `bfin_info_to_howto`, `bfin_bfd_reloc_type_lookup`, `bfin_bfd_reloc_name_lookup`.
- Link-time mode flags: global `elf32_bfin_code_in_l1` and `elf32_bfin_data_in_l1`, written into `e_flags` by `elf32_bfin_final_write_processing`.
- Normal ELF path: `bfin_check_relocs`, `bfin_relocate_section`, dynamic-symbol hooks, copy-reloc adjustment path, private-flag merge/print helpers.
- FDPIC path: `struct bfinfdpic_elf_link_hash_table`, `struct bfinfdpic_relocs_info`, `_bfinfdpic_*` helpers, `bfinfdpic_check_relocs`, `bfinfdpic_relocate_section`, GOT/PLT sizing in `_bfinfdpic_size_got_plt`, EH-frame encoding hooks, discard/recompute flow for relaxed `.eh_frame`.
- Embedded relocs: `bfd_bfin_elf32_create_embedded_relocs` serializes runtime relocation records into `.emreloc`.

Dependencies/integration:
- Heavy use of generic BFD/ELF linker infrastructure: `elf_hash_table`, `_bfd_final_link_relocate`, `_bfd_elf_*`, `RELOC_FOR_GLOBAL_SYMBOL`, GC vtable helpers, program-header/segment queries, ELF dynamic tag writers.
- Architecture definitions come from `elf/bfin.h`; local prototype dependency from `elf32-bfin.h`.
- Integrates with ld emulation via global L1 flags and via backend macro overrides before `elf32-target.h`.

Risks:
- `bfin_pltpc_reloc` is explicitly a TODO stub that returns success without doing real relocation work.
- Several reloc handlers depend on Blackfin-specific instruction-layout quirks, including manual `addr - 2` compensation and even-address enforcement; these are easy places for silent encoding bugs.
- FDPIC logic is large and stateful: symbol/addend keyed hash tables, two-pass sizing/assignment, REL dynamic relocations with addends kept in-place, and segment-crossing checks. Small changes can break ABI layout or loader expectations.
- Non-FDPIC dynamic handling still contains unsupported/unfinished areas (`BFD_ASSERT(0)` for PLT/copy-reloc related paths, explicit “does not currently support the generation of copy relocations”).
- Many invariants are guarded by `BFD_ASSERT`; release builds may turn some structural problems into later corruption instead of early failure.

Study notes:
- Read this as two backends in one file: normal ELF first, FDPIC second, then final target-vector macro wiring.
- The FDPIC half is centered on symbol+addend classification (`bfinfdpic_relocs_info`) before actual relocation; understanding that table explains GOT/PLT/function-descriptor allocation.
- The comments around FDPIC relocation planning are unusually valuable; they document intended ABI/layout policy better than the code structure alone.
