## `sources/binutils-gdb/bfd/elf-eh-frame.c`

Purpose: linker-side `.eh_frame` / `.eh_frame_hdr` optimizer for BFD ELF backends. It parses CIE/FDE records, prunes discarded-function FDEs, merges equivalent CIEs, rewrites encodings toward PC-relative forms, adjusts symbol/reloc offsets after compaction, and emits either DWARF2 or compact EH headers.

Important symbols/configuration:
- `struct cie`: normalized CIE key material for deduplication, including augmentation data, encodings, personality reference, and initial CFA instructions.
- Byte/LEB/CFA helpers: `read_byte`, `skip_bytes`, `skip_leb128`, `read_uleb128`, `read_sleb128`, `skip_cfa_op`, `skip_non_nops`.
- Encoding helpers: `get_DW_EH_PE_width`, `read_value`, `write_value`, `make_pc_relative`.
- Parsing/collection: `_bfd_elf_parse_eh_frame_entry`, `_bfd_elf_parse_eh_frame`, `_bfd_elf_end_eh_frame_parsing`.
- GC/merge/edit path: `_bfd_elf_gc_mark_fdes`, `find_merged_cie`, `_bfd_elf_discard_section_eh_frame`, `offset_adjust`, `_bfd_elf_eh_frame_section_offset`.
- Emission: `_bfd_elf_write_section_eh_frame_entry`, `_bfd_elf_write_section_eh_frame`, `_bfd_elf_write_section_eh_frame_hdr`, plus default backend hooks `_bfd_elf_eh_frame_address_size`, `_bfd_elf_can_make_relative`, `_bfd_elf_encode_eh_address`.

Dependencies/integration:
- Tightly coupled to BFD ELF internals: `elf_link_hash_table`, `eh_frame_hdr_info`, `eh_frame_sec_info`, `eh_cie_fde`, relocation cookies, section GC hooks, and backend vtable hooks in `elf_backend_data`.
- Uses architecture/backend callbacks for EH pointer size, relative-encoding eligibility, GOT/GP interpretation, hidden-symbol handling, compact EH opcodes/encodings.
- Integrates with linker GC, symbol adjustment, section sizing, final section-content writing, and `.eh_frame_hdr` generation.

Risks:
- Parser is intentionally strict; unknown augmentation chars, unsupported 64-bit `.eh_frame` lengths, malformed CFA streams, or unexpected reloc layouts disable header generation.
- Many offset/size rewrites rely on exact augmentation layout assumptions, especially around `'z'`, `'R'`, `'L'`, `'P'`, and `DW_CFA_set_loc`.
- Architecture-specific handling is partial in places (`DW_EH_PE_datarel`, AArch64 augmentation letters, aligned personality encodings).
- Several comments note limitations: no `octets_per_byte` support, no support for `DW_CFA_set_loc` inside CIE instructions, and incomplete handling of discarded-section reloc filtering.

Study notes:
- Read this as a pipeline: parse input records -> mark live FDEs/CIEs -> compute new offsets -> patch encodings/relocs -> build header tables.
- `removed` means logical deletion during compaction, not immediate physical deletion; actual buffer movement happens later in `_bfd_elf_write_section_eh_frame`.
- Return sentinels from `_bfd_elf_eh_frame_section_offset` are important ABI behavior: `-1` means deleted record, `-2` means runtime reloc no longer needed after PC-relative conversion.

## `sources/binutils-gdb/bfd/elf-hppa.h`

Purpose: shared PA-RISC ELF backend support used by both 32-bit and 64-bit BFD targets. It defines relocation howto metadata, maps generic/assembler relocation inputs to PA-specific ELF relocation types, and provides PA-specific section/header/write helpers.

Important symbols/configuration:
- `ARCH_SIZE` macro remaps several functions/macros to 32-bit or 64-bit variants (`ELF_R_TYPE`, `elf_hppa_reloc_final_type`, `elf_hppa_final_link`, etc.).
- `elf_hppa_howto_table`: the central relocation descriptor table, indexed by PA ELF relocation number and built with `HOWTO`.
- `elf_hppa_reloc_final_type`: converts a base relocation plus instruction `format` and selector `field` into the actual PA relocation type; this is the core semantic mapper.
- `bfd_elf_hppa_gen_reloc_type`: allocates a relocation-type array for callers that want BFD relocs derived from a generic/base form.
- Lookup/translation helpers: `elf_hppa_info_to_howto`, `elf_hppa_info_to_howto_rel`, `elf_hppa_reloc_type_lookup`, `elf_hppa_reloc_name_lookup`.
- Backend behavior helpers: `elf_hppa_is_local_label_name`, `elf_hppa_fake_sections`, `elf_hppa_final_write_processing`, `elf_hppa_sort_unwind`, `elf_hppa_action_discarded`.

Dependencies/integration:
- Depends on PA relocation enums/selectors (`R_PARISC_*`, `R_HPPA_*`, `e_fsel`, `e_lsel`, etc.) and BFD `HOWTO`/ELF relocation infrastructure.
- `elf_hppa_fake_sections` encodes ABI quirks for `.PARISC.unwind`, including `sh_type`, `sh_info`, and `sh_entsize`.
- `elf_hppa_final_write_processing` updates ELF header flags from `bfd_get_mach`.
- `elf_hppa_sort_unwind` postprocesses `.PARISC.unwind` contents before final output.

Risks:
- `elf_hppa_reloc_final_type` is a dense switch matrix with many `R_PARISC_NONE` fallbacks; unsupported selector/format combinations silently degrade to “no relocation” at this layer.
- The file codifies historical ABI quirks rather than abstract rules; comments explicitly call some behavior hacks or unclear.
- `elf_hppa_info_to_howto` uses `ELF32_R_TYPE`, while `elf_hppa_info_to_howto_rel` uses `ELF_R_TYPE`; consumers must choose the correct one for class/format.
- The unwind-section typing and `sh_entsize = 4` behavior are historical and not obviously self-consistent from the comments.

Study notes:
- The howto table is data-driven ABI surface; the function logic mainly decides which table entry applies.
- For PA-RISC, field selectors materially change relocation kind, not just relocation arithmetic. That is the main concept to internalize.
- `.PARISC.unwind` handling is an important integration seam because it affects emitted section headers and final sort order.

## `sources/binutils-gdb/bfd/elf-ifunc.c`

Purpose: common ELF support for `STT_GNU_IFUNC` during linking. It creates required sections and allocates PLT/GOT/relocation space for IFUNC definitions under PIC, PIE, dynamic executable, and static executable modes.

Important symbols/configuration:
- `_bfd_elf_create_ifunc_sections`: creates `.rel[a].ifunc` for PIC or `.iplt`, `.rel[a].iplt`, and `.igot[.plt]` for static executables, based on backend flags like `rela_plts_and_copies_p`, `plt_not_loaded`, `plt_readonly`, `want_got_plt`.
- `_bfd_elf_allocate_ifunc_dyn_relocs`: main sizing/policy routine. It decides whether IFUNC uses PLT, GOT, both, and where dynamic relocations are stored.
- Key policy variables: `use_plt`, `need_dynreloc`, `avoid_plt`, `h->pointer_equality_needed`, `h->ref_regular`, `h->plt.refcount`, `h->got.refcount`.

Dependencies/integration:
- Uses `elf_backend_data` sizing/alignment info and the global `elf_link_hash_table`.
- Mutates linker-owned sections (`splt`, `sgotplt`, `srelplt`, `srelgot`, `iplt`, `igotplt`, `irelplt`, `irelifunc`) and hash-entry offsets (`h->plt.offset`, `h->got.offset`).
- Integrates with later backend-specific `finish_dynamic_symbol` logic via offset/state decisions made here.

Risks:
- Pointer-equality semantics are a central correctness hazard. The code explicitly rejects some executable cases unless built as PIE or without PLT-based ambiguity.
- Allocation logic is branchy and mode-sensitive; section choice differs across PIC, dynamic executable, and static executable.
- It uses sentinel offsets like `(bfd_vma) -1` to mean “use GOTPLT / no GOT / no PLT”, so later code must interpret those consistently.
- The comment-based contract about `.got.plt` holding real function addresses versus `.got` holding PLT addresses is subtle and easy to misuse.

Study notes:
- Read this as policy, not relocation application: it only reserves space and encodes later decisions.
- The biggest conceptual split is “resolver call path” versus “symbol value materialization path”; IFUNC may need different storage for branches and address-taking.
- `head` relocation chains determine whether extra IFUNC resolver relocations are emitted and where they live.

## `sources/binutils-gdb/bfd/elf-linker-x86.h`

Purpose: x86-specific option bridge between `ld` and BFD ELF backends. It defines structured linker parameters for CET, LAM, PLT generation, TLS ABI tagging, relocation reporting, and ISA-level reporting.

Important symbols/configuration:
- `enum elf_x86_prop_report`: bitmask-like control for warning/error reporting about missing IBT/SHSTK properties.
- `enum elf_x86_isa_level_report`: controls reporting of needed/used x86-64 ISA levels.
- `struct elf_linker_x86_params`: packed option set with many bitfields:
  - CET/LAM generation: `ibtplt`, `ibt`, `shstk`, `lam_u48`, `lam_u57`.
  - Link behavior: `no_reloc_overflow_check`, `static_before_all_inputs`, `has_dynamic_linker`, `report_relative_reloc`, `mark_plt`.
  - TLS ABI tagging knobs: `gnu2_tls_version_tag`, `gnu_tls_version_tag`.
  - ISA reporting/config: `isa_level`, `isa_level_report`.
  - Property report controls: `cet_report`, `lam_u48_report`, `lam_u57_report`.
  - Call padding config: `call_nop_as_suffix`, `call_nop_byte`.
- Exported API: `bfd_elf_linker_x86_set_options`.

Dependencies/integration:
- This header is a configuration contract, not implementation. Actual behavior lives in x86 backend code that consumes `bfd_link_info` plus these params.
- Fields directly correspond to ELF GNU property generation, PLT style, and ABI dependency tagging decisions.

Risks:
- Many options are interdependent but validation is not visible here; callers must set coherent combinations.
- Several fields encode tristate behavior numerically (`0/1/2`) rather than separate enums, so misuse is easy.
- The “report” enums are bitfields; combining severity and property-type flags correctly matters.

Study notes:
- This file is best treated as a stable frontend/backend ABI for x86 linker flags.
- The distinction between “generate property/tag” and “report missing property/tag” is explicit and separate.

## `sources/binutils-gdb/bfd/elf-linux-core.h`

Purpose: Linux ELF core-note ABI definitions for `PRPSINFO`, plus inline host-to-target endian serialization helpers for several 32-bit/64-bit and uid/gid-width variants.

Important symbols/configuration:
- External ABI structs:
  - `elf_external_linux_prpsinfo32_ugid32`
  - `elf_external_linux_prpsinfo32_ugid16`
  - `elf_external_linux_prpsinfo64_ugid32`
  - `elf_external_linux_prpsinfo64_ugid16`
- Inline serializers:
  - `swap_linux_prpsinfo32_ugid32_out`
  - `swap_linux_prpsinfo32_ugid16_out`
  - `swap_linux_prpsinfo64_ugid32_out`
  - `swap_linux_prpsinfo64_ugid16_out`
- All structs use `char[]` fields to preserve ABI layout independent of host C type sizes.

Dependencies/integration:
- Depends on `struct elf_internal_linux_prpsinfo` and BFD endian helpers like `bfd_put_8/16/32/64`.
- Intended for writing ELF corefile note-section payloads; the helpers translate internal host-endian representation into target-endian external note layout.

Risks:
- `strncpy` copies fixed-width `pr_fname` and `pr_psargs` without explicit terminator enforcement; this matches fixed-field ABI practice but requires callers to understand truncation/nontermination.
- ABI correctness depends on choosing the right struct variant for target uid/gid width and ELF class.
- The explicit `gap[4]` in 64-bit variants is layout-sensitive; any mismatch with target ABI would corrupt note interpretation.

Study notes:
- This is pure serialization/layout code. The main value is in documenting Linux core ABI differences across old/new ports.
- The use of `ATTRIBUTE_NONSTRING` signals that these fixed buffers are not necessarily NUL-terminated strings.

## `sources/binutils-gdb/bfd/elf-m10200.c`

Purpose: complete 32-bit ELF backend support for Matsushita MN10200, including relocation definitions, final relocation application, relaxation, and backend target registration.

Important symbols/configuration:
- Relocation ABI:
  - `enum reloc_type` defines `R_MN10200_*`.
  - `elf_mn10200_howto_table` describes semantics for each relocation.
  - `mn10200_reloc_map`, `bfd_elf32_bfd_reloc_type_lookup`, `bfd_elf32_bfd_reloc_name_lookup`, `mn10200_info_to_howto` provide lookup/mapping.
- Final relocation path:
  - `mn10200_elf_final_link_relocate` applies relocations directly, including signed-range overflow checks and PC-relative bias adjustments.
  - `mn10200_elf_relocate_section` walks section relocs, resolves locals/globals, handles discarded sections, and reports relocation errors.
- Relaxation path:
  - `mn10200_elf_relax_delete_bytes` physically shrinks section contents and updates relocs and symbols.
  - `mn10200_elf_relax_section` performs multiple instruction-size optimizations: 24->16 bit branches/calls, 16->8 bit branches, branch-pair simplification, and several 24->16 immediate/displacement/address rewrites.
  - `mn10200_elf_symbol_address_p` prevents deleting/reordering bytes across symbol boundaries.
- Relocated-content hook:
  - `mn10200_elf_get_relocated_section_contents` uses cached relaxed contents and custom relocation logic instead of the generic path.
- Backend registration is at the bottom via `elf32-target.h` macros.

Dependencies/integration:
- Depends heavily on BFD ELF relocation/link macros like `RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_elf_rela_local_sym`, and discarded-section helpers.
- Relaxation mutates cached section contents, relocation arrays, and symbol tables in place, then relies on the rest of the linker honoring those cached structures.
- Final target hooks wire this file into generic ELF backend infrastructure.

Risks:
- Relaxation logic is opcode-pattern driven and architecture-specific; correctness depends on exact instruction encodings around relocation offsets.
- Several transforms rely on signed-fit heuristics and assumptions about relocation meaning (`abs24`, `imm24`, `d24` sharing the same reloc form).
- In-place deletion updates locals/globals/relocs, so any missed reference would corrupt layout.
- The relaxer may require repeated passes (`*again = true`); convergence depends on caller orchestration.

Study notes:
- This file is a good example of old-style BFD backend design: table-driven reloc metadata plus handwritten relax/relocate code.
- The relaxer is the most interesting part: it couples relocation semantics to concrete opcode rewriting and section shrinking.
- Pay attention to how section contents become cached authoritative state once relaxation starts; that is key to understanding later relocation and output behavior.
