# Research: sources/binutils-gdb/bfd/elfnn-loongarch.c

Source group: `group-000132-12ce36278c81`
Grouped report: `Docs/researches/groups/group-000132-12ce36278c81_research.md`

## `sources/binutils-gdb/bfd/elfnn-loongarch.c`
- **Purpose:** LoongArch-specific BFD/ELF backend for `NN`-bit targets. It owns the linker/backend behavior for relocation decoding, GOT/PLT creation, TLS model handling, IFUNC treatment, relaxation, `DT_RELR` packing, dynamic section finalization, and LoongArch core-note parsing.
- **Important symbols/configuration:**
  - Per-symbol/per-object state: `struct loongarch_elf_link_hash_entry` (`tls_type`), `_bfd_loongarch_elf_obj_tdata` (local GOT TLS types), `struct loongarch_elf_link_hash_table` (dynamic sections, IFUNC/local-symbol tables, DT_RELR state, pending delete ops), `struct loongarch_elf_section_data` (section-local RELR tracking).
  - Backend constants/macros define ABI behavior: PLT/GOT entry sizes, `elf_backend_*` feature flags, TLS/GOT state bits (`GOT_TLS_GD`, `GOT_TLS_IE`, `GOT_TLS_GDESC`, etc.), and relocation classification helpers like `IS_LOONGARCH_TLS_TRANS_RELOC`.
  - Major pipeline functions:
    - setup/sizing: `loongarch_elf_create_got_section`, `loongarch_elf_create_dynamic_sections`, `loongarch_elf_check_relocs`, `loongarch_elf_late_size_sections`
    - relocation/linking: `loongarch_elf_relocate_section`, `perform_relocation`
    - dynamic finalization: `loongarch_elf_finish_dynamic_symbol`, `loongarch_elf_finish_dynamic_sections`
    - relaxation: `loongarch_elf_relax_section` and helpers for TLS, PC-relative, calls, alignment
    - `DT_RELR`: `record_relr*`, `sort_relr`, `loongarch_elf_size_relative_relocs`, `loongarch_elf_finish_relative_relocs`
- **Dependencies:** Heavy use of BFD/ELF internals from `elf-bfd.h`, `elfxx-loongarch.h`, and `elf/loongarch.h`; instruction encodings/macros from `opcode/loongarch.h`; hash/object alloc utilities via `htab`, `objalloc`, and `splay-tree`.
- **Integration role:** This file plugs into generic BFD through the macro table at the end (`elf_backend_check_relocs`, `elf_backend_relocate_section`, `bfd_elfNN_bfd_relax_section`, etc.). It is effectively the LoongArch ELF linker backend implementation behind generic linker flows.
- **Notable behavior/details:**
  - Tracks local `STT_GNU_IFUNC` symbols in a custom hash so local IFUNCs can be treated like globals for relocation/dynamic purposes.
  - TLS handling is sophisticated: records symbol access mode, supports DESC/IE/LE transitions, allocates different GOT layouts, and rewrites instructions during relaxation.
  - `DT_RELR` is implemented as a relaxation-like pass, with explicit machinery to avoid normal relaxation while layout is mid-mutation.
  - Relaxation can physically delete instructions and then repair reloc offsets, symbol values/sizes, and RELR offsets using pending-delete splay trees.
- **Risks / sharp edges:**
  - Very stateful and order-dependent; correctness relies on exact relocation adjacency patterns, especially `R_LARCH_RELAX`-paired sequences.
  - Manual instruction encoding/rewriting and many relocation-specific branches make overflow/sign-extension bugs easy to introduce.
  - Global static relocation stack/queue (`larch_opc_stack`, `larch_reloc_queue`) is simple but non-reentrant and debug-oriented.
  - Several paths `abort()` on invariant violations; backend assumes generic linker phases call it in the expected order.
  - DT_RELR, IFUNC, GOT low-bit tagging, and delete-vs-NOP relaxation interact in subtle ways and are likely regression hotspots.
- **Study notes:** Best reading order is `check_relocs -> late_size_sections -> relax_section -> relocate_section -> finish_dynamic_symbol/sections`. Pay attention to:
  - how `got.offset` low bits are reused as “initialized” tags,
  - how PC-relative HI/LO reloc pairs are recorded and resolved,
  - how local vs global IFUNC and local vs preemptible TLS paths diverge,
  - how pass-based relaxation switches from byte deletion to NOP replacement after alignment handling.
