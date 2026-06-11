# Research: sources/binutils-gdb/bfd/elf32-m68hc1x.h

Source group: `group-000109-1bceee5e8076`
Grouped report: `Docs/researches/groups/group-000109-1bceee5e8076_research.md`

## `sources/binutils-gdb/bfd/elf32-m68hc1x.h`
- Purpose: shared declarations and data structures for HC11/HC12 ELF backends.
- Important symbols/config:
  - Exported linker ABI symbol names:
    - `__bank_start`
    - `__bank_size`
    - `__bank_virtual`
  - `struct elf32_m68hc11_stub_hash_entry`: records one generated far-call trampoline, including target section/value and final stub location.
  - `struct m68hc11_page_info`: compact model of banked-memory translation, including virtual base, physical window, mask/size/shift, and resolved `trampoline_addr`.
  - `struct m68hc11_elf_link_hash_table`: extends `elf_link_hash_table` with page info, stub hash table, stub BFD/sections, callback for creating stub sections, and function pointers for target-specific stub sizing/building.
  - `m68hc11_elf_hash_table(p)`: typed accessor that checks `elf_hash_table_id == M68HC11_ELF_DATA`.
- Dependencies/integration:
  - Includes `elf/m68hc11.h`, so enum/constants for flags and relocations come from the target ELF definition.
  - Declares the cross-file API used by `elf32-m68hc11.c` and `elf32-m68hc12.c`: shared relocation handlers, bank helpers, symbol hook/merge hook, file-header init, stub setup/size/build.
- Risks:
  - Comments describe `__bank_page_size`, but the public macro name in this header is `BFD_M68HC11_BANK_SIZE_NAME` / `__bank_size`; readers must trust the implementation over the prose.
  - `m68hc11_elf_hash_table` depends on the backend ID `M68HC11_ELF_DATA`; misuse with a mismatched `link_info` will yield `NULL`.
- Study notes:
  - This header is the best compact map of the shared backend’s state model.
  - The comments explain the exact bank-translation formulas used later by relocation and stub code.
