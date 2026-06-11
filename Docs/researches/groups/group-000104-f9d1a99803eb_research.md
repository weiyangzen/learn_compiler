## `sources/binutils-gdb/bfd/elf32-csky.c`

- Purpose: full 32-bit C-SKY ELF backend for BFD, covering relocation semantics, dynamic linking, GOT/PLT/TLS handling, linker stub generation, ELF attribute merging, GC hooks, core-note parsing, and final target registration via `elf32-target.h`.
- Important symbols/config:
  - `csky_elf_howto_table[]` is the central relocation ABI table; indices are expected to match ELF relocation numbers exactly.
  - `csky_archs[]`, `bfd_csky_arch()`, and `bfd_csky_abi()` drive arch/ABI compatibility and e_flags merging.
  - Stub machinery is built around `elf32_csky_stub_hash_entry`, `csky_elf_link_hash_table`, `elf32_csky_size_stubs()`, and `elf32_csky_build_stubs()`.
  - Dynamic-link constants include `ELF_DYNAMIC_INTERPRETER`, `PLT_ENTRY_SIZE`, `PLT_ENTRY_SIZE_P`, `GOT_MAX_SIZE`, and `TCB_SIZE`.
  - `need_reverse_bits` and `csky_get_insn_32`/`csky_put_insn_32` encode C-SKY-specific 32-bit instruction word layout handling.
- Dependencies visible here: core BFD/ELF infrastructure (`bfd.h`, `bfdlink.h`, `elf-bfd.h`, `libbfd.h`), C-SKY ABI/opcode definitions (`elf/csky.h`, `opcode/csky.h`), and local declarations in `elf32-csky.h`.
- Integration role:
  - Implements backend hooks for reloc lookup, `check_relocs`, `relocate_section`, dynamic section sizing/finalization, section GC, special symbol handling, object-attribute merging, and coredump parsing.
  - Exposes stub lifecycle entry points consumed elsewhere via `elf32-csky.h`.
  - Final macro block binds all of this into the BFD target vectors `csky_elf32_be_vec` and `csky_elf32_le_vec`.
- Risks and sharp edges:
  - The file explicitly relies on contiguous numbering between `BFD_RELOC_CKCORE_*` and `R_CKCORE_*`; any enum drift silently breaks lookup.
  - Several relocations are placeholders or marked unimplemented (`R_CKCORE_COPY` comment, many `HOWTO(...,0,0,0,...)` entries).
  - Multiple global/static flags (`check_got_overflow`, `need_reverse_bits`, `read_content_substitute`, `use_branch_stub`) make behavior stateful and harder to reason about.
  - Attribute merge code sometimes emits warnings while also setting `bfd_error_wrong_format`, so “warning” paths can still poison the link state.
  - Stub grouping and branch-range logic are complex and tightly coupled to section ordering/output layout.
- Study notes:
  - Good reading order: relocation table -> `csky_elf_check_relocs()` -> `csky_elf_relocate_section()` -> dynamic section sizing/finalization -> stub sizing/building -> attribute/e_flags merge.
  - TLS flows are split across `csky_allocate_dynrelocs()`, `csky_elf_late_size_sections()`, and the TLS relocation cases in `csky_elf_relocate_section()`.

## `sources/binutils-gdb/bfd/elf32-csky.h`

- Purpose: small public header for the C-SKY stub/section-list API used by the linker backend.
- Important symbols:
  - `elf32_csky_build_stubs`
  - `elf32_csky_size_stubs`
  - `elf32_csky_next_input_section`
  - `elf32_csky_setup_section_lists`
- Dependencies: uses BFD types like `bfd`, `bfd_link_info`, and `bfd_section`, but provides no local data structures.
- Integration role: this is the contract between the large backend implementation in `elf32-csky.c` and external linker code that orchestrates stub sizing/building and input-section ordering.
- Risks:
  - The header exposes only function prototypes, so callers must already know the required sequencing and invariants from the implementation.
  - No include guards or local includes are shown here; it assumes inclusion in a context where BFD types are already defined.
- Study notes:
  - Read this after `elf32-csky.c` to identify the narrow externally consumed surface amid the much larger backend.

## `sources/binutils-gdb/bfd/elf32-d10v.c`

- Purpose: 32-bit D10V ELF backend with REL relocations, basic relocation lookup, GC/vtable handling, and final section relocation.
- Important symbols/config:
  - `USE_REL 1` selects REL rather than RELA.
  - `elf_d10v_howto_table[]` defines the D10V relocation encodings.
  - `d10v_reloc_map[]` maps generic BFD reloc codes to ELF relocation numbers.
  - `extract_rel_addend()` and `insert_rel_addend()` recover/store addends from instruction fields for REL processing.
- Dependencies: standard BFD ELF backend headers plus `elf/d10v.h` for relocation numbers and machine constants.
- Integration role:
  - Supplies lookup hooks (`bfd_elf32_bfd_reloc_type_lookup`, `bfd_elf32_bfd_reloc_name_lookup`), `d10v_info_to_howto_rel`, GC mark/check hooks, and `elf32_d10v_relocate_section`.
  - Ends by binding the backend into `elf32-target.h` with D10V machine IDs.
- Risks:
  - No GOT/PLT or dynamic-link complexity is present; functionality is narrow and assumes generic ELF machinery is sufficient elsewhere.
  - REL addend extraction is manual and depends on correct masks/bit positions in the howto table.
  - `elf32_d10v_relocate_section()` assumes relocation types index directly into `elf_d10v_howto_table`.
- Study notes:
  - This file is a compact example of a simpler ELF backend: compare its `check_relocs` and `relocate_section` against the much heavier C-SKY implementation.

## `sources/binutils-gdb/bfd/elf32-d30v.c`

- Purpose: 32-bit D30V ELF backend focused on custom relocation application for D30V instruction encodings, with both REL and RELA howto decoding.
- Important symbols/config:
  - `bfd_elf_d30v_reloc()` handles the unusual 32-bit reloc spanning two 32-bit instruction words and can rewrite out-of-range PC-relative branches as absolute.
  - `bfd_elf_d30v_reloc_21()` handles packed 6/12/18-bit field relocations used by several PC-relative forms.
  - `elf_d30v_howto_table[]` defines all relocation encodings and wires special handlers directly into `special_function`.
  - Separate `d30v_info_to_howto_rel()` and `d30v_info_to_howto_rela()` support both relocation formats.
- Dependencies: core BFD/ELF headers and `elf/d30v.h`.
- Integration role:
  - Primarily provides relocation decode/application tables; unlike more complex backends, it does not define custom `relocate_section` or dynamic-link hooks.
  - Target registration happens through the trailing macro block and `elf32-target.h`.
- Risks:
  - Overflow/range handling is handwritten and instruction-format-specific.
  - The reloc handlers mix generic ELF relocation flow with custom instruction packing, so bitfield mistakes would corrupt emitted code silently.
  - No GC/dynamic relocation support is visible here; behavior relies heavily on generic backend defaults.
- Study notes:
  - Start with `bfd_elf_d30v_reloc()` and `bfd_elf_d30v_reloc_21()` to understand why this backend needs custom `special_function` handlers instead of a custom section relocator.

## `sources/binutils-gdb/bfd/elf32-dlx.c`

- Purpose: 32-bit DLX ELF backend using REL relocations, with custom handling for `%hi/%lo`, PC-relative branches/jumps, and GC-related vtable relocations.
- Important symbols/config:
  - `skip_dlx_elf_hi16_reloc` is a global behavior switch exposed by `set_dlx_skip_hi16_flag()`.
  - `_bfd_dlx_elf_hi16_reloc()` compensates for GAS behavior around `%hi` relocations.
  - `elf32_dlx_relocate16()` and `elf32_dlx_relocate26()` implement DLX-specific PC-relative branch/jump relocation and require source/target to remain in the same output section.
  - Main howto table `dlx_elf_howto_table[]` is supplemented by standalone special howtos for rel16/rel26/hi16/lo16.
- Dependencies: core BFD ELF headers, `elf/dlx.h`, and local declaration header `elf32-dlx.h`.
- Integration role:
  - Supplies reloc lookup by code/name, `info_to_howto_rel`, a small `check_relocs` GC hook, and target registration macros.
  - Uses `#define` aliases near the top so local function names become the backend hooks consumed by `elf32-target.h`.
- Risks:
  - The file calls out multiple “hack” paths and comments about assembler/linker mismatch; behavior is intentionally workaround-heavy.
  - `skip_dlx_elf_hi16_reloc` is global state affecting relocation semantics process-wide.
  - `ELF_MAXPAGESIZE` is marked `FIXME` and explicitly described as wrong.
  - Branch/jump relocators reject cross-section control flow, which is a strong backend constraint.
- Study notes:
  - The most instructive parts are the `%hi/%lo` workaround and the split between table-driven relocations versus bespoke branch/jump handlers.

## `sources/binutils-gdb/bfd/elf32-dlx.h`

- Purpose: tiny public header exposing the DLX hi16-relocation behavior toggle.
- Important symbols:
  - `set_dlx_skip_hi16_flag(int)` returns the new flag value after updating the global backend switch.
- Dependencies: none beyond normal C/C++ linkage support.
- Integration role: provides the external control point for the `skip_dlx_elf_hi16_reloc` hack used in `elf32-dlx.c`.
- Risks:
  - This exposes mutable global backend state instead of a per-link or per-BFD setting.
- Study notes:
  - Read alongside `_bfd_dlx_elf_hi16_reloc()` to see what behavior the flag actually disables.

## `sources/binutils-gdb/bfd/elf32-epiphany.c`

- Purpose: 32-bit Epiphany ELF backend with relocation definitions, final relocation application, and a placeholder multi-pass section relaxer.
- Important symbols/config:
  - `epiphany_elf_howto_table[]` defines the relocation encodings; the `AHOW` macro compresses repetitive howto initialization.
  - `epiphany_reloc_type_lookup()` and `epiphany_reloc_name_lookup()` expose table lookup.
  - `epiphany_elf_relax_section()` manages a stateful page-by-page relaxation pass, but the actual page relaxation call is compiled out with `#if 0`.
  - `epiphany_final_link_relocate()` customizes `HIGH`, `LOW`, `SIMM11`, and `IMM11` packing before falling back to generic relocation.
  - `epiphany_elf_relocate_section()` is the backend’s final relocation driver.
- Dependencies: core BFD ELF headers, `elf/epiphany.h`, and `libiberty.h`.
- Integration role:
  - Registers relocation lookup, RELA howto decoding, relocation execution, relaxation, and GC capability for the little-endian Epiphany target.
  - Uses `elf_symbol_leading_char '_'`, which is notable target configuration.
- Risks:
  - Relaxation logic is stateful (`first_section`, `search_addr`, `page_start`, `page_end`, `pass`, `new_pass`, `changed`) and incomplete because the real page transformer is disabled.
  - Some relocation names in the howto table appear copy-pasted incorrectly for `R_EPIPHANY_16_PCREL` and `R_EPIPHANY_32_PCREL`.
  - `ELF_MAXPAGESIZE` is set despite the comment saying “No pages on the EPIPHANY”, so this is a toolchain convention rather than hardware paging.
- Study notes:
  - For relocation semantics, focus on `epiphany_final_link_relocate()`.
  - For linker optimization behavior, note that the relax pass is scaffolding more than finished implementation in the visible code.
