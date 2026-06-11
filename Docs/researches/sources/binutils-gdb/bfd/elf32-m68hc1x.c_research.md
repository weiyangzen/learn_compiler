# Research: sources/binutils-gdb/bfd/elf32-m68hc1x.c

Source group: `group-000109-1bceee5e8076`
Grouped report: `Docs/researches/groups/group-000109-1bceee5e8076_research.md`

## `sources/binutils-gdb/bfd/elf32-m68hc1x.c`
- Purpose: shared ELF linker/backend implementation for both HC11 and HC12 families. It owns stub hash management, far-call trampoline discovery/building, bank-window address translation, special relocation behavior, GC/vtable relocation handling, section relocation, ELF flag merging/printing, and banked-memory ABI flag synthesis.
- Important symbols/config:
  - `struct m68hc11_elf_link_hash_table` support is instantiated here via `m68hc11_elf_hash_table_create`; it adds stub bookkeeping on top of the generic ELF linker hash table.
  - Stub path:
    - `stub_hash_newfunc`, `m68hc12_add_stub`, `elf32_m68hc11_setup_section_lists`, `elf32_m68hc11_size_stubs`, `elf32_m68hc11_build_stubs`, `m68hc11_elf_export_one_stub`.
    - Stub symbols are exported as `tramp.<target-name>`.
  - Bank configuration:
    - `m68hc11_elf_get_bank_parameters` initializes defaults and overrides them from linker-visible symbols `__bank_start`, `__bank_virtual`, `__bank_size`, plus `__far_trampoline`.
    - `m68hc11_addr_is_banked`, `m68hc11_phys_addr`, `m68hc11_phys_page` implement the bank translation model used everywhere else.
  - Special reloc helpers:
    - `m68hc11_elf_ignore_reloc`: relaxation-marker reloc no-op.
    - `m68hc11_elf_special_reloc`: partial support for bank-related reloc types during relocatable/output modes.
- Relocation/integration role:
  - `elf32_m68hc11_check_relocs` only records GNU vtable GC metadata; no GOT/PLT model exists here.
  - `elf32_m68hc11_relocate_section` is the main final-link relocator for both HC11 and HC12:
    - resolves local/global symbols through BFD macros;
    - substitutes far-function references with generated stubs when a 16-bit relocation targets a far symbol;
    - translates addresses through bank mapping for `PAGE`, `LO16`, `24`, and ordinary `16` relocs;
    - handles HC12 XGATE/S12 shared-RAM address remapping and warnings;
    - warns about bank crossing, banked-to-flat references, and far-symbol misuse.
- ELF flags/ABI role:
  - `_bfd_m68hc11_elf_merge_private_bfd_data` enforces ABI compatibility for integer width, double width, and HC12/HCS12 machine compatibility, then merges remaining `e_flags`.
  - `_bfd_m68hc11_elf_print_private_bfd_data` formats CPU, ABI, bank-model, and XGATE offsetting flags.
  - `elf32_m68hc11_init_file_header` scans output sections and sets `E_M68HC12_BANKS` if banked virtual addresses are present.
- Dependencies:
  - Consumed by both `elf32-m68hc11.c` and `elf32-m68hc12.c` through backend macros and shared declarations in `elf32-m68hc1x.h`.
  - Depends on BFD ELF symbol/relocation helpers, generic linker callbacks, and target constants from `elf/m68hc11.h`.
- Risks:
  - Many behaviors depend on special symbol names being present and correctly placed; missing `__far_trampoline` or bank symbols silently changes codegen paths.
  - `m68hc11_elf_special_reloc` aborts in a remaining case; unexpected call paths would hard-fail.
  - XGATE relocation handling uses hardcoded shared-RAM offsets (`0xC000`), with warnings instead of full verification for some out-of-range cases.
  - Stub discovery keys by symbol name; identical names in differing contexts could be subtle if upstream guarantees weaken.
- Study notes:
  - Read this file together with the per-target wrapper files: the wrappers define the relocation tables and stub byte sequences, this file defines most linker behavior.
  - The shared code is unusually warning-heavy: many banking problems are diagnosed but not always fatal.
