## `sources/binutils-gdb/bfd/coff-arm.c`
- Purpose: ARM COFF backend for BFD. It defines ARM/Thumb relocation howtos, ARM-specific link-time relocation handling, ARM/Thumb interworking glue generation, private flag merging, and final target vectors via `coffcode.h`.
- Important symbols/configuration: `aoutarm_std_reloc_howto[]` is the central relocation table, split by `ARM_WINCE`; `coff_arm_relocate_section()` is the custom linker relocation driver; `coff_arm_link_hash_table` carries global linker state for glue sections; `APCS_*`, `INTERWORK_*`, and `SET_*` macros encode ARM ABI/private-flag policy; `ARM2THUMB_GLUE_SECTION_NAME` / `THUMB2ARM_GLUE_SECTION_NAME` and related entry-name macros define stub naming/layout.
- Dependencies: heavy use of generic BFD/COFF infrastructure from `bfd.h`, `libbfd.h`, `coff/internal.h`, `libcoff.h`, `coffcode.h`; ARM-specific headers `coff/arm.h`, `cpu-arm.h`, and local declarations in `coff-arm.h`; optional PE handling behind `COFF_WITH_PE`.
- Integration role: plugs ARM behavior into generic COFF by defining `coff_bfd_reloc_type_lookup`, `coff_relocate_section`, `coff_bfd_merge_private_bfd_data`, `coff_final_link_postscript`, etc. It also exposes interworking helpers consumed by the linker/emulation layer (`bfd_arm_get_bfd_for_interworking`, `bfd_arm_process_before_allocation`, `bfd_arm_allocate_interworking_sections`).
- Relocation details: `coff_arm_reloc()` handles partial-inplace addend adjustment; `aoutarm_fix_pcrel_26()` rewrites 26-bit ARM branch encodings and converts them to `ARM_26D`; `coff_thumb_pcrel_common()` handles Thumb branch encodings for 9/12/23-bit forms, with endian-specific packing for `ARM_THUMB23`.
- Interworking/stubs: the file synthesizes ARM->Thumb and Thumb->ARM veneers, records stub symbols before allocation, allocates glue sections later, and patches call sites during final link. `support_old_code` selects a larger Thumb->ARM sequence compatible with non-interworking-aware ARM code.
- Risks: many `abort()` paths on unexpected relocation sizes/forms; explicit FIXME/TODO comments note duplicated generic-linker logic, missing dedicated DONE relocations for Thumb PCREL, no trampoline generation for out-of-range branches, and possible storage leak when reading relocs before allocation.
- Study notes: focus on three phases separately: relocation lookup (`coff_arm_rtype_to_howto`), per-section relocation/link-time stub insertion (`coff_arm_relocate_section`), and ABI/private-flag consistency (`coff_arm_merge_private_bfd_data`, `_bfd_coff_arm_set_private_flags`). The file is highly compile-time-configured by `ARM_WINCE`, `COFF_WITH_PE`, and `COFF_IMAGE_WITH_PE`.

## `sources/binutils-gdb/bfd/coff-arm.h`
- Purpose: small public interface for ARM COFF interworking support used outside this C file, especially from linker-side code.
- Important symbols: declares `bfd_arm_allocate_interworking_sections`, `bfd_arm_process_before_allocation`, and `bfd_arm_get_bfd_for_interworking`.
- Dependencies: relies on BFD core types `bfd` and `struct bfd_link_info`; implementation lives in `coff-arm.c`.
- Integration role: this header is the handshake point between the ARM COFF backend and the linker/emulation code that decides when to create and size glue sections.
- Risks: no additional abstractions or comments about ordering constraints beyond one-line descriptions; callers must know the required sequencing from implementation/comments elsewhere.
- Study notes: read this header together with the interworking block in `coff-arm.c`; the API surface is intentionally narrow.

## `sources/binutils-gdb/bfd/coff-bfd.c`
- Purpose: exposes COFF symbol-table accessors for code outside the core BFD COFF internals.
- Important symbols: `bfd_coff_get_syment()` returns a canonicalized `internal_syment`; `bfd_coff_get_auxent()` returns a requested auxiliary entry and resolves deferred pointer-based indices.
- Dependencies: uses `coff_symbol_from()`/COFF native symbol layout from `coff-bfd.h`, plus `obj_raw_syments(abfd)` from COFF object data.
- Integration role: provides external consumers a safe way to read COFF-native symbol/aux records from generic `asymbol` objects.
- Behavior details: both functions validate that the symbol is truly backed by a COFF native symbol; `fix_value`, `fix_tag`, `fix_end`, and `fix_scnlen` convert cached pointers back into raw symbol-table indexes/offsets and then clear the fixup flags.
- Risks: mutates cached native-entry state by clearing fixup flags, so repeated calls are stateful; `fix_line` is explicitly unhandled.
- Study notes: this is a thin boundary layer, not relocation logic. The main thing to understand is how BFD stores COFF-native entries inside `coff_symbol_type` and lazily materializes raw indexes.

## `sources/binutils-gdb/bfd/coff-bfd.h`
- Purpose: public COFF-facing declarations and lightweight data structures used outside the backend core.
- Important symbols/configuration: `struct coff_comdat_info` stores COMDAT-associated symbol identity; `struct coff_section_tdata` is per-section COFF private data including swapped relocs, cached contents, nearest-line cache fields, COMDAT info, and backend-private `tdata`; accessor macros `coff_section_data`, `bfd_coff_get_comdat_section`, and `coff_symbol_from`.
- Dependencies: assumes BFD sections use `used_by_bfd` for backend-private storage and that `bfd_family_coff(...)` plus `tdata.coff_obj_data` identify COFF-backed symbols.
- Integration role: shared contract for consumers that need COMDAT metadata, raw COFF section data, or native symbol access; declares external helpers `bfd_coff_get_syment`, `bfd_coff_get_auxent`, and `bfd_coff_set_symbol_class`.
- Risks: `coff_section_tdata` is a heterogeneous cache bag; correctness depends on backend code populating `used_by_bfd` consistently. Macros expose raw internals with minimal type safety.
- Study notes: this header explains what COFF-specific state BFD attaches to sections and symbols; it is useful context before reading any per-architecture COFF backend.

## `sources/binutils-gdb/bfd/coff-go32.c`
- Purpose: DJGPP-specific i386 COFF backend customization layered on top of `coff-i386.c`.
- Important symbols/configuration: compile-time feature defines enable long section names, GNU linkonce support, and long filenames; `COFF_SECTION_ALIGNMENT_ENTRIES` hard-codes section alignment policy; `_bfd_go32_mkobject`, `_bfd_go32_swap_scnhdr_in`, `_bfd_go32_swap_scnhdr_out` override object and section-header behavior.
- Dependencies: includes `coff-i386.c` after redefining `coff_mkobject` and section-header swap hooks; depends on generic COFF macros like `GET_SCNHDR_*` and `PUT_SCNHDR_*`.
- Integration role: reuses the generic i386 COFF backend but adjusts object creation and section-header encoding for DJGPP conventions.
- Behavior details: `_bfd_go32_mkobject()` allocates `coff_data_type`, marks `go32 = true`, and enables long section names from backend info. Section-header swap code packs/unpacks line-number counts differently for executables, sharing the PE-style overflow scheme where `.text` uses `s_nreloc` high bits to extend `s_nlnno`.
- Risks: executable/non-executable behavior branches on `.text` by name and `EXEC_P`; line-number overflow sets `bfd_error_file_truncated` and returns `0`; relocation overflow is signaled indirectly via `IMAGE_SCN_LNK_NRELOC_OVFL`.
- Study notes: this file is mostly format-encoding policy. Read it as “i386 COFF plus DJGPP-specific SCNHDR quirks,” not as an independent backend.

## `sources/binutils-gdb/bfd/coff-i386.c`
- Purpose: main i386 COFF backend, with optional PE-specific behavior, relocation tables, relocation/link-time logic, and target-vector definitions.
- Important symbols/configuration: `howto_table[]` maps i386/PE relocation encodings to BFD howtos; `coff_i386_reloc()` handles partial-inplace adjustments and common-symbol quirks; `coff_i386_rtype_to_howto()` computes addends for linker relocation; `coff_pe_i386_relocate_section()` handles PE `R_SECTION` fixups before delegating.
- Dependencies: generic BFD/COFF headers, `coff/i386.h`, optional `coff/pe.h`, and `coffcode.h`; PE behavior is controlled by `COFF_WITH_PE`.
- Integration role: defines both the generic i386 COFF target and, when enabled, PE/bigobj variants. It wires backend hooks (`coff_bfd_reloc_type_lookup`, `coff_rtype_to_howto`, optional local-label classifier) into `coffcode.h`.
- Relocation details: `CALC_ADDEND` is a backend macro that corrects addends for common symbols and PC-relative cases; `coff_i386_reloc()` compensates for COFF relocatable-link behavior and for PE/non-PE interoperability; `in_reloc_p()` controls `.reloc` emission for PE.
- PE-specific logic: `coff_pe_i386_relocate_section()` resolves `R_SECTION` relocations to 1-based output-section indexes and suppresses them from later generic processing by zeroing the type.
- Risks: several comments describe hacky or format-dependent compensation, especially around PE PC-relative handling and common-symbol adjustment; `coff_i386_reloc_type_lookup()` calls `BFD_FAIL()` on unsupported codes instead of quietly returning `NULL`.
- Study notes: the file mixes three layers: relocation encoding, COFF/PE format quirks, and final `bfd_target` declaration. Follow the data flow from `howto_table[]` to `coff_i386_rtype_to_howto()` to `coff_i386_reloc()`.

## `sources/binutils-gdb/bfd/coff-ia64.c`
- Purpose: minimal PE-only IA-64 COFF backend.
- Important symbols/configuration: `#error non-PE COFF unsupported`; `howto_table[]` only contains `EMPTY_HOWTO (0)`; `ia64coff_object_p()` customizes format probing for PE images before delegating to `coff_object_p`.
- Dependencies: depends on `coff/ia64.h`, `coff/pe.h`, generic COFF infrastructure, and `coffcode.h`.
- Integration role: primarily supplies a target vector and enough PE-format validation to identify IA-64 COFF/PE objects. Relocation handling is intentionally stubbed.
- Behavior details: `ia64coff_object_p()` validates DOS and NT signatures, then seeks to a synthetic position so that generic `coff_object_p()` can read the expected PE COFF header layout.
- Risks: relocation support is effectively absent (`in_reloc_p()` always false, empty howto table); target acceptance depends on PE-header probing hacks and will reject non-PE inputs immediately.
- Study notes: this is a skeletal backend. The main thing to understand is the format-detection shim rather than relocation or linker semantics.

## `sources/binutils-gdb/bfd/coff-loongarch64.c`
- Purpose: minimal PE-only LoongArch64 COFF backend.
- Important symbols/configuration: `pe_loongarch64_std_reloc_howto[]` is empty; `RTYPE2HOWTO` always sets `howto = NULL`; `SWAP_IN_RELOC_OFFSET`/`SWAP_OUT_RELOC_OFFSET` define 32-bit reloc-offset handling; `in_reloc_p()` emits base relocations for non-PC-relative relocations.
- Dependencies: uses `coff/loongarch64.h`, `coff/pe.h`, `libiberty.h`, and generic `coffcode.h`.
- Integration role: provides a `bfd_target` named `pei-loongarch64` with standard COFF/PE jump tables but no actual relocation implementation.
- Risks: relocation lookup/handling is unimplemented, so this backend appears limited to object recognition and generic plumbing; any consumer expecting relocation semantics will hit null howtos.
- Study notes: compare with `coff-riscv64.c`; both are thin target shells that reserve space for future relocation work.

## `sources/binutils-gdb/bfd/coff-mcore.c`
- Purpose: PE-only MCore COFF backend with architecture-specific relocation table and custom relocation/link logic.
- Important symbols/configuration: `mcore_coff_howto_table[]` defines MCore relocations including unsupported PC-relative immediates, `ADDR32`, `PCREL_32`, `JSR_IMM11BY2`, and `RVA`; `mcore_hash_table` extends linker-global COFF state; `coff_mcore_relocate_section()` is the custom final-link relocation driver.
- Dependencies: relies on `coff/mcore.h`, `coff/pe.h`, `libcoff.h`, and `coffcode.h`; PE image-base handling is built into `coff_mcore_rtype_to_howto()` and `mcore_emit_base_file_entry()`.
- Integration role: supplies MCore relocation/name lookup hooks, relocation execution, `.reloc` emission policy, and final target vectors through `coffcode.h`.
- Behavior details: unsupported relocations call `mcore_coff_unsupported_reloc()` and return `bfd_reloc_notsupported`; `coff_mcore_rtype_to_howto()` contains special addend handling for `RVA` and PC-relative relocs; `coff_mcore_relocate_section()` refuses endian-mismatched links, resolves symbols/sections manually, then uses `_bfd_relocate_contents` or `_bfd_final_link_relocate` depending on reloc type.
- Risks: several comments mark logic as guesses or incomplete (`sec->vma - 2` for PC-relative addend, “XXX fixme” around non-RVA relocation style); some howtos are intentionally unsupported; the file references TOC/import/thunk fields in its hash table but the visible excerpt does not use them.
- Study notes: this backend is more hand-written than the skeletal PE backends but still has obvious unfinished areas. Track `mcore_coff_reloc_type_lookup` -> `coff_mcore_rtype_to_howto` -> `coff_mcore_relocate_section`.

## `sources/binutils-gdb/bfd/coff-mips.c`
- Purpose: MIPS ECOFF backend, combining generic COFF section machinery with ECOFF-specific symbol/debug/relocation formats and MIPS relocation semantics.
- Important symbols/configuration: `mips_howto_table[]` defines MIPS ECOFF relocations (`REFHALF`, `REFWORD`, `JMPADDR`, `REFHI`, `REFLO`, `GPREL`, `LITERAL`, `PCREL16`); `mips_ecoff_backend_data` is the central backend descriptor; `mips_relocate_section()` is the ECOFF final/relocatable link relocation engine.
- Dependencies: depends on both COFF and ECOFF stacks: `coff/internal.h`, `coff/ecoff.h`, `libcoff.h`, `libecoff.h`, plus swapped-structure headers from `coffswap.h` and `ecoffswap.h`.
- Integration role: this backend does not use `coffcode.h`; instead it builds an `ecoff_backend_data` structure and three `bfd_target`s (`ecoff-littlemips`, `ecoff-bigmips`, `ecoff-biglittlemips`) around ECOFF-specific swap/relocation hooks.
- Relocation details: `mips_generic_reloc()` short-circuits many relocatable-output cases; `mips_refhi_reloc()` and `mips_reflo_reloc()` cooperate through a saved HI-reloc list to handle carry from LO to HI; `mips_gprel_reloc()` uses `_gp` / cached GP values and can emit `bfd_reloc_dangerous` if `_gp` is missing.
- Format handling: custom `mips_ecoff_swap_reloc_in/out()` pack and unpack the compact ECOFF reloc bitfields; `mips_adjust_reloc_in()` sets howtos and adjusts GP-relative addends for internal relocs.
- Link-time behavior: `mips_relocate_section()` supports both relocatable and final links, converts external relocs to section relocs when possible, updates external reloc records in place, and applies special overflow checking for `MIPS_R_JMPADDR` upper-PC-bit rules.
- Risks: many hard assertions/`abort()`s on impossible section mappings or unexpected debugging-symbol cases; REFHI/REFLO pairing is delicate; GP-relative correctness depends on `_gp` discovery and cached ECOFF data.
- Study notes: this is the richest file in the set. Separate it into four topics: ECOFF swap layer, relocation howtos, HI/LO/GP special cases, and `ecoff_backend_data` assembly.

## `sources/binutils-gdb/bfd/coff-riscv64.c`
- Purpose: minimal PE-only RISC-V 64-bit COFF backend.
- Important symbols/configuration: `RTYPE2HOWTO` always yields `NULL`; `in_reloc_p()` only tests `howto->pc_relative`; the target is declared as `"coff-riscv64-little"`.
- Dependencies: uses `coff/riscv64.h`, `coff/pe.h`, `libiberty.h`, and generic `coffcode.h`.
- Integration role: contributes a COFF/PE target vector with standard jump tables and object-format plumbing, but no architecture-specific relocation implementation.
- Risks: there is no relocation table or lookup logic visible, so relocation-capable operations will be incomplete; `in_reloc_p()` assumes a non-null `howto`, which is notable given `RTYPE2HOWTO` sets `NULL`.
- Study notes: like `coff-loongarch64.c`, this is a target-registration stub. The visible code is more about format presence than functional linker support.
