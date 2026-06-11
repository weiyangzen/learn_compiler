## `sources/binutils-gdb/bfd/elf32-ppc.h`
Purpose: PowerPC ELF backend interface/header for linker-to-BFD coordination. Despite the comment saying “64-bit ELF”, the filename and contents are a shared PPC support header used by the `bfd` backend layer rather than a full implementation unit.

Important symbols/configuration:
- `enum ppc_elf_plt_type`: selects PLT layout strategy: `PLT_OLD`, `PLT_NEW`, `PLT_VXWORKS`, with `PLT_UNSET` as initialization/default state.
- `struct ppc_elf_params`: linker/backend policy bundle.
  - PLT knobs: `plt_style`, `plt_stub_align`, `emit_stub_syms`, `no_tls_get_addr_opt`.
  - codegen/relaxation/workaround knobs: `branch_trampolines`, `ppc476_workaround`, `pagesize_p2`, `pagesize`.
  - correctness/compat flags: `pic_fixup`, `vle_reloc_fixup`.
- Exported hooks:
  - parameter/setup: `ppc_elf_link_params`, `ppc_elf_select_plt_layout`
  - PLT/TLS decisions: `ppc_elf_inline_plt`, `ppc_elf_tls_setup`, `ppc_elf_tls_optimize`
  - symbol/segment cleanup: `ppc_elf_maybe_strip_sdata_syms`, `ppc_finish_symbols`, `ppc_elf_modify_segment_map`

Dependencies:
- BFD core types such as `bfd`, `asection`, `bfd_vma`, `bfd_link_info`.
- Hidden-visibility ABI via `ATTRIBUTE_HIDDEN`.

Integration role:
- Serves as the contract between linker policy code and PPC ELF backend implementation files.
- Centralizes backend tuning flags so higher-level linker logic can request PPC-specific layout/workaround behavior without exposing implementation details.

Risks:
- Many fields are plain `int` booleans; backend behavior depends on disciplined initialization by callers.
- The header exposes policy but not invariants; misuse of combinations like PLT mode plus TLS options could cause backend inconsistencies elsewhere.
- Comment/file-name mismatch suggests historical accretion; easy to misread scope.

Study notes:
- Read this together with the PPC ELF implementation that defines these hooks to see when each parameter is consumed.
- `pic_fixup` and `vle_reloc_fixup` are notable because they record backend-detected conditions, not just user options.

## `sources/binutils-gdb/bfd/elf32-pru.c`
Purpose: Full BFD ELF backend for TI PRU, covering relocation decoding, final relocation application, linker relaxation, diff-reloc maintenance, and target registration.

Important symbols/configuration:
- Relocation metadata:
  - `elf_pru_howto_table_rel[]` defines PRU relocation semantics using `HOWTO`.
  - `lookup_howto()` lazily builds `elf_code_to_howto_index` for fast relocation-type lookup.
  - `pru_reloc_map[]` maps generic `BFD_RELOC_*` codes to PRU ELF reloc IDs.
- Special relocation handlers:
  - `pru_elf32_do_pmem_relocate`: masks PMEM addresses to `0x3fffff`, reflecting PRU program-memory addressing rules.
  - `pru_elf32_do_s10_pcrel_relocate`: custom handling for non-contiguous branch-offset fields via `GET_BROFF_SIGNED`/`SET_BROFF_URAW`.
  - `pru_elf32_do_u8_pcrel_relocate`: rejects LOOP targets `< 2`.
  - `pru_elf32_do_ldi32_relocate`: patches paired LDI instructions and detects old swapped-instruction object files.
- Main linker hook:
  - `pru_elf32_relocate_section()` handles REL and RELA, local/global symbol resolution, discarded-section handling, and per-reloc final application.
- Relaxation support:
  - `pru_elf_relax_delete_bytes()` shrinks code and updates reloc offsets, addends, diff-reloc contents, and symbol values/sizes.
  - `pru_elf32_relax_section()` collapses `R_PRU_LDI32` to `R_PRU_U16` when upper 16 bits are zero.
- Backend wiring:
  - permits both REL and RELA (`elf_backend_may_use_rel_p`, `elf_backend_may_use_rela_p`)
  - target name/symbol: `"elf32-pru"`, `pru_elf32_vec`

Dependencies:
- BFD/ELF internals: `_bfd_final_link_relocate`, `_bfd_elf_link_read_relocs`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, `RELOC_AGAINST_DISCARDED_SECTION`.
- PRU ISA helpers/macros from `elf/pru.h` and `opcode/pru.h`: instruction field extract/set, branch offset helpers, register selectors.
- Uses section-content caching in `elf_section_data(sec)->this_hdr.contents`.

Integration role:
- Converts PRU assembler/emitter relocations into final linked instruction/data encodings.
- Implements linker relaxation that changes both code bytes and relocation graph; this is important for code-size optimization and correctness of GNU diff relocs.
- Exposes all backend entry points expected by `elf32-target.h`.

Risks:
- Heavy dependence on instruction encoding macros; a mismatch with assembler/opcode definitions would silently corrupt code.
- Relaxation mutates section bytes, relocation offsets, local/global symbol tables, and addends together; this is correctness-sensitive.
- `SWAP_VALS` uses XOR-swap; safe here, but fragile style if aliases ever occur.
- Several paths assume invariant object formats and use `BFD_ASSERT`, so malformed or legacy objects can hard-fail.

Study notes:
- The most important flow is `lookup_howto` -> `pru_elf32_relocate_section` -> special `do_*_relocate` helpers.
- Diff-reloc maintenance is a notable backend-specific detail: shrinking code requires updating already-materialized difference values in section contents, not just reloc metadata.
- The `R_PRU_LDI32` relaxation path is the key optimization feature in this file.

## `sources/binutils-gdb/bfd/elf32-rl78.c`
Purpose: RL78 ELF backend implementing relocation lookup, complex expression reloc evaluation, PLT-like thunking for 16-bit code references, ABI flag merging, and extensive linker relaxation.

Important symbols/configuration:
- Relocation tables/macros:
  - `RL78REL` and `RL78_OP_REL` build `rl78_elf_howto_table[]`.
  - Table includes standard direct relocs, internal relax markers (`R_RL78_RH_RELAX`, `R_RL78_RH_SFR`, `R_RL78_RH_SADDR`), and stack-based expression relocs (`R_RL78_SYM`, `R_RL78_OP*`, `R_RL78_ABS*`).
  - `rl78_reloc_map[]` maps generic BFD relocs to RL78-specific ones.
- Complex reloc evaluator:
  - `rl78_stack[]` and `rl78_stack_top` implement a tiny VM stack.
  - `rl78_compute_complex_reloc()` interprets symbolic/math operators, section-size/top operators, ROM/RAM-top operators, and terminal ABS/PCREL encodings.
  - `check_overflow()` applies overflow policy from `howto`.
- Relocation application:
  - `rl78_special_reloc()` handles assembler-time complex reloc sequences in non-linker contexts.
  - `rl78_elf_relocate_section()` is the final-link path; it resolves symbols, synthesizes low-memory PLT thunks for `R_RL78_DIR16S` if target code is outside RL78 16-bit reachable space, and writes relocation results.
- ABI/object flags:
  - `_start` and `__datastart` are used by `get_romstart()`/`get_ramstart()`.
  - `rl78_elf_merge_private_bfd_data()` checks CPU-class flags and 64-bit-double compatibility.
  - `bfd_elf32_rl78_set_target_flags()` controls `no_warn_mismatch`.
- Relaxation and thunking:
  - `rl78_elf_check_relocs()` reserves `.plt` entries for long function references.
  - `rl78_elf_early_size_sections()` allocates `.plt` contents.
  - `rl78_elf_finish_dynamic_sections()` sanity-checks filled PLT entries.
  - `rl78_elf_relax_plt_section()` removes unnecessary thunks once symbol placement becomes known.
  - `rl78_elf_relax_section()` performs instruction shrinking, branch shortening, addr16-to-saddr/sfr rewrites, and alignment-gap reduction.
  - `elf32_rl78_relax_delete_bytes()` updates section contents, relocs, symbols, and sizes after deletions.

Dependencies:
- Core BFD/ELF linker machinery and many helper macros from `elf/rl78.h`.
- Uses synthetic linker-created `.plt` section despite this not being ELF dynamic linking in the usual sense; it is really a low-memory thunk area.

Integration role:
- Bridges RL78 ISA/addressing constraints into the generic ELF linker.
- Important dual role:
  - relocation semantics, including expression-evaluation relocs emitted by gas
  - code-size/correctness relaxation driven by special `RH_RELAX` markers
- The `.plt` support is architecture-specific thunking for 16-bit function references, not standard shared-library PLT machinery.

Risks:
- Global static caches in `get_romstart()`/`get_ramstart()` and global expression stack state mean backend code is not reentrant and assumes serialized linker usage.
- Relaxation is invasive: deleting bytes requires synchronized updates to reloc offsets, symbol values/sizes, and alignment markers.
- CPU-flag merge logic has architecture-specific policy branches; mixing “ANY_CPU”, G10, and G13/G14 objects can fail in non-obvious ways.
- The complex-reloc VM can report divide-by-zero and stack overflow/underflow only at link time.

Study notes:
- The two central ideas are:
  - stack-machine expression relocs
  - linker relaxation driven by `R_RL78_RH_RELAX` markers
- `valid_16bit_address()` explains why `.plt` thunks exist: RL78 needs low-memory stubs for 16-bit references to higher code addresses.
- `relax_addr16[]` is a compact opcode rewrite table worth studying alongside the relax loop.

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

## `sources/binutils-gdb/bfd/elf32-rx.h`
Purpose: minimal public declaration header for RX backend extensions used outside `elf32-rx.c`.

Important symbols/configuration:
- `rx_additional_link_map_text(bfd *obfd, struct bfd_link_info *info, FILE *mapfile)`

Dependencies:
- BFD types and standard `FILE *` consumer context are implied by the declaration site.

Integration role:
- Lets other linker code call the RX-specific mapfile augmentation routine without importing the full backend implementation.
- Narrow interface suggests the vector-table/mapfile feature is the main cross-file API exported by the RX backend.

Risks:
- No include guards are shown in the snippet; likely depends on surrounding build conventions or single-include usage.
- Header exposes only one helper, so most RX backend functionality remains internal and tightly coupled to the `.c` file.

Study notes:
- Use together with `rx_additional_link_map_text()` in `elf32-rx.c`; the header exists primarily to make that reporting hook externally visible.

## `sources/binutils-gdb/bfd/elf32-s12z.c`
Purpose: S12Z ELF backend with a small relocation set and a few target-specific relocation quirks, especially for odd Freescale-compatible addend encoding and 18-bit operand addressing.

Important symbols/configuration:
- Relocation handlers:
  - `opru18_reloc()`: writes an 18-bit address into a 24-bit operand encoding where the top bit is displaced; explicitly references S12Z operand/postbyte layout.
  - `shift_addend_reloc()`: compatibility shim for object files whose low 15 addend bits carry unknown flags; shifts addends right on input and left on output.
- Relocation metadata:
  - `elf_s12z_howto_table[]` defines:
    - `R_S12Z_NONE`
    - `R_S12Z_OPR`
    - `R_S12Z_UKNWN_2`
    - `R_S12Z_PCREL_7_15`
    - `R_S12Z_EXT24`
    - `R_S12Z_EXT18`
    - `R_S12Z_CW32`
    - `R_S12Z_EXT32`
  - `R_S12Z_CW32` is explicitly described as schizophrenic/legacy: sometimes RELA-like, sometimes REL-like depending on producer/section.
- Lookup helpers:
  - `s12z_reloc_map[]`
  - `bfd_elf32_bfd_reloc_type_lookup()`
  - `bfd_elf32_bfd_reloc_name_lookup()`
  - `s12z_info_to_howto_rel()`
- Target setup:
  - `s12z_elf_set_mach_from_flags()` sets `bfd_arch_s12z`.
  - Backend is configured with `elf_info_to_howto_rel`, not RELA.

Dependencies:
- Core BFD/ELF APIs and `elf/s12z.h`.
- Assumes `bfd_octets_per_byte == 1`.

Integration role:
- Provides just enough backend logic for S12Z ELF relocation reading/writing and target identification.
- Compared with PRU/RL78/RX, this backend is intentionally small and mostly table-driven, with only two nontrivial relocation helpers.

Risks:
- `shift_addend_reloc()` encodes compatibility with undocumented producer behavior; semantics are intentionally opaque.
- `bfd_elf32_bfd_reloc_type_lookup()` prints directly with `printf` on miss, which is unusual for library/backend code and may indicate debug-era behavior leaking into normal paths.
- The `R_S12Z_CW32` mixed REL/RELA behavior is a likely interoperability trap.
- `R_S12Z_UKNWN_2` is explicitly unknown-purpose, so support is definition-only.

Study notes:
- Focus on the two special relocation helpers; they are the only real architecture-specific logic here.
- This file is a good contrast with the larger backends: mostly relocation-table registration plus a few compatibility hacks.
- The target is wired as big-endian only (`TARGET_BIG_NAME "elf32-s12z"`).
