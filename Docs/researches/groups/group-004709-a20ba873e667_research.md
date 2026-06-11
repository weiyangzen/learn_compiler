## `sources/elfutils/libcpu/riscv_disasm.c`
- Purpose: implements `riscv_disasm`, a full instruction decoder/formatter for RISC-V variable-length instructions, including compressed 16-bit forms, standard 32-bit forms, and fallback hex rendering for longer/undefined encodings.
- Important symbols: `regnames`/`fregnames`; `known_csrs` plus `compare_csr`; formatting helpers `ADD_CHAR`/`ADD_STRING`/`ADD_NSTRING`; output callback contract via `DisasmOutputCB_t`.
- Dependencies: `libeblP.h` for `Ebl` and ELF class (`ELFCLASS32` vs 64-bit behavior), `memory-access.h` for endian-safe unaligned reads, libc formatting/string utilities.
- Integration role: architecture-specific backend for elfutils disassembly; builds mnemonic + operand arrays, then renders through a generic format-string mini-engine (`%m`, `%oN`, `%a`, etc.) before calling `outcb`.
- Risks: large hand-written decode tables are brittle; several `TODO translate address` cases mean branch/jump targets are printed numerically rather than symbolically; CSR name table is partial and tied to a 2019-era spec snapshot; invalid/reserved encodings sometimes become raw hex, sometimes pseudo-mnemonics.
- Study notes: the function is split first by instruction length, then by opcode-derived `idx`; many aliases/pseudoinstructions are normalized here (`nop`, `ret`, `mv`, `li`, `seqz`, `neg`, etc.), so semantic output is richer than raw opcode decoding.

## `sources/elfutils/libcpu/x86_64_disasm.c`
- Purpose: thin wrapper that specializes the shared i386 disassembler for x86-64.
- Important symbols/config: preprocessor remaps `i386_disasm` to `x86_64_disasm`, sets `DISFILE`, `MNEFILE`, and defines `X86_64` before including `i386_disasm.c`.
- Dependencies: compile-time inclusion of generated/architecture-specific decode tables `x86_64_dis.h` and `x86_64.mnemonics`.
- Integration role: reuse-through-inclusion pattern keeps i386/x86-64 decode logic centralized while swapping tables and target-specific conditionals.
- Risks: heavy macro/include specialization can hide symbol origin and complicate debugging; correctness depends on the included shared file honoring these macros consistently.
- Study notes: this file itself has no runtime logic; the real behavior lives in the included `i386_disasm.c`.

## `sources/elfutils/libdw/Makefile.am`
- Purpose: automake recipe for building `libdw` as a static archive, PIC archive, shared object, installed headers, and an internal test program.
- Important configuration: `AM_CPPFLAGS` pulls in `libebl`, `libelf`, `libdwelf`; `libdw_a_SOURCES` enumerates most of libdw; `VERSION = 1`; manifest files aggregate objects from sibling libraries into `libdw.a`.
- Dependencies: links against `../libebl`, `../backends`, `../libcpu`, `../libdwelf`, `../libdwfl`, `../libdwfl_stacktrace`, plus system libs `-ldl -lz -pthread`.
- Integration role: this is the composition point showing that `libdw` is not standalone; its archive and shared object absorb object lists from several elfutils subprojects.
- Risks: manifest-based aggregation is fragile if object lists drift; `--whole-archive` shared linking can expose duplicate/ordering issues; generated `known-dwarf.h` only updates in `MAINTAINER_MODE`.
- Study notes: `dwarf_srclang_check` is the only explicit check here; `libdw.manifest` is generated from object outputs and used as an extra dependency.

## `sources/elfutils/libdw/cfi.c`
- Purpose: executes DWARF Call Frame Information programs and materializes a `Dwarf_Frame` state for a target PC.
- Important symbols: `duplicate_frame_state`, `enough_registers`, `require_cfa_offset`, `execute_cfi`, `cie_cache_initial_state`, `__libdw_frame_at_address`; macro helpers `cfi_assert` and `register_rule`.
- Dependencies: `dwarf.h` CFI opcodes, backend ABI defaults via `ebl_openbackend`/`ebl_abi_cfi`, `encoded-value.h` for `DW_CFA_set_loc`, memory-access/LEB readers, `cfi.h` frame/CIE/FDE structures.
- Integration role: core unwinding interpreter for `.debug_frame`/`.eh_frame`; caches CIE-derived initial state, overlays backend ABI rules, then runs FDE instructions to compute register/CFA recovery rules.
- Risks: complex bounds/state machine code; dynamic register table growth must remain overflow-safe; ABI-specific hacks (`default_same_value`, SPARC `GNU_window_save`, AArch64 `ra_sign_state`) encode cross-architecture policy in one interpreter.
- Study notes: only LOC-advancing opcodes exit the switch to update row intervals; expression rules store section offsets rather than parsed ops, deferring parsing to consumers like `dwarf_frame_cfa`.

## `sources/elfutils/libdw/cfi.h`
- Purpose: internal interface and data model for libdw CFI parsing/execution.
- Important symbols: `struct dwarf_cie`, `struct dwarf_fde`, `struct Dwarf_CFI_s`, `enum dwarf_frame_rule`, `struct dwarf_frame_register`, `struct Dwarf_Frame_s`, and prototypes for cache/CIE/FDE/frame helpers.
- Dependencies: `libdwP.h`, `libelfP.h`, ELF `EI_*` constants, search trees and locking macros, `memory-access.h` via `BYTE_ORDER_DUMMY`.
- Integration role: shared contract between CFI readers, cache management, and frame query APIs.
- Risks: many fields are tightly coupled to parser assumptions; bitfield packing in `dwarf_frame_register` can be layout-sensitive; `default_same_value` and fake backend states are semantic policy knobs.
- Study notes: `cfa_offset` rules are encoded as a synthetic `DW_OP_bregx` in `cfa_data.offset`, which simplifies later CFA consumers.

## `sources/elfutils/libdw/cie.c`
- Purpose: caches and decodes Common Information Entries used by frame unwinding.
- Important symbols: `compare_cie`, `intern_new_cie`, `__libdw_find_cie`, `__libdw_intern_cie`.
- Dependencies: `cfi.h`, `encoded-value.h`, `eu-search.h`, `dwarf_next_cfi` entry parsing.
- Integration role: turns public `Dwarf_CIE` parse results into persistent internal `struct dwarf_cie` records stored in `cache->cie_tree`.
- Risks: augmentation parsing is permissive only when `z` is present; unsupported/unknown augmentation without sizing aborts the CIE; absolute-pointer encodings are canonicalized by host ELF class assumptions.
- Study notes: augmentation handling here decides FDE address encoding, LSDA encoding, signal-frame marking, and whether FDE augmentation data is self-sized.

## `sources/elfutils/libdw/dwarf.h`
- Purpose: central public DWARF constant catalog for unit types, tags, attributes, forms, ops, CFI opcodes, EH encodings, languages, etc.
- Important symbols: huge enums such as `DW_TAG_*`, `DW_AT_*`, `DW_FORM_*`, `DW_OP_*`, `DW_CFA_*`, `DW_EH_PE_*`, `DW_LANG_*`, `DW_LNAME_*`.
- Dependencies: none beyond standard preprocessing; consumed broadly across libdw/libcpu and likely public callers.
- Integration role: ABI surface for libdw and shared semantic vocabulary across the repository subset.
- Risks: this file encodes standards and vendor extensions; mistakes propagate widely; comments note legacy typos, deprecated values, and forward-looking DWARF6 additions.
- Study notes: useful anchor for interpreting many helpers in this subset, especially attribute/form-specific dispatch in `dwarf_form*` and CFI opcode handling in `cfi.c`.

## `sources/elfutils/libdw/dwarf_abbrev_hash.c`
- Purpose: instantiates a concurrent dynamic hash table implementation for DWARF abbreviation objects and pulls in a local `next_prime` implementation.
- Important symbols/config: macro rebinding of `next_prime`, inclusion of `dynamicsizehash_concurrent.c`, then inclusion of `../lib/next_prime.c`.
- Dependencies: `dwarf_sig8_hash.h`, `libdwP.h`, generic concurrent hash template machinery.
- Integration role: build-time template instantiation rather than handwritten hash logic.
- Risks: include-based templating obscures ownership and symbol generation; subtle macro ordering matters.
- Study notes: actual hash API shape is defined by the header macros in `dwarf_abbrev_hash.h`.

## `sources/elfutils/libdw/dwarf_abbrev_hash.h`
- Purpose: configures the generic concurrent hash template for `Dwarf_Abbrev *`.
- Important symbols/config: `NAME Dwarf_Abbrev_Hash`, `TYPE Dwarf_Abbrev *`, then inclusion of `dynamicsizehash_concurrent.h`.
- Dependencies: the generic template header.
- Integration role: provides typed hash declarations used by CU abbreviation caches.
- Risks: almost entirely macro-driven; collisions or misuse are hidden in template code not shown here.
- Study notes: read together with `dwarf_abbrev_hash.c`; this pattern repeats elsewhere in elfutils.

## `sources/elfutils/libdw/dwarf_abbrevhaschildren.c`
- Purpose: public helper returning an abbrev’s `has_children` flag.
- Important symbols: `dwarf_abbrevhaschildren`.
- Dependencies: `libdwP.h` for `Dwarf_Abbrev` layout.
- Integration role: tiny accessor around parsed abbreviation metadata.
- Risks: returns `-1` on `NULL`, not a strict boolean.
- Study notes: behavior mirrors other libdw “return scalar or -1 on error” APIs.

## `sources/elfutils/libdw/dwarf_addrdie.c`
- Purpose: resolves an address to the containing DIE by consulting `.debug_aranges`.
- Important symbols: `dwarf_addrdie`.
- Dependencies: `__libdw_getdieranges`, `dwarf_getarange_addr`, `dwarf_getarangeinfo`, `dwarf_offdie`.
- Integration role: convenience path from PC/address to compilation unit DIE via arange index.
- Risks: only as good as aranges coverage; if aranges are absent/incomplete, lookup fails even if DIE data exists elsewhere.
- Study notes: this is a wrapper pipeline with no fallback scanning.

## `sources/elfutils/libdw/dwarf_aggregate_size.c`
- Purpose: computes aggregate type size recursively from DWARF metadata, especially arrays and subranges.
- Important symbols: `get_type`, `array_size`, internal `aggregate_size`, public/versioned `dwarf_aggregate_size`.
- Dependencies: many libdw accessors (`dwarf_attr_integrate`, `dwarf_formref_die`, `dwarf_peel_type`, `dwarf_child`, `dwarf_tag`, `dwarf_language`, `dwarf_language_lower_bound`, etc.).
- Integration role: higher-level semantic query derived from raw type DIE graphs.
- Risks: recursion capped at `MAX_DEPTH 256`; multiplication overflow is not checked for `count_total * stride`; the `DW_TAG_enumeration_type` branch appears to iterate children of `die` rather than `child`, worth scrutiny.
- Study notes: supports `DW_AT_count`, `DW_AT_upper_bound`, optional `DW_AT_lower_bound`, signedness inference from the subrange type encoding, and byte/bit strides.

## `sources/elfutils/libdw/dwarf_arrayorder.c`
- Purpose: returns `DW_AT_ordering` as an `int`.
- Important symbols: versioned `dwarf_arrayorder`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: simple attribute accessor.
- Risks: `-1` conflates missing attribute and other failures.
- Study notes: representative of many small one-attribute wrappers in `libdw`.

## `sources/elfutils/libdw/dwarf_attr.c`
- Purpose: fetches a specific attribute from a DIE without following abstract/specification indirections.
- Important symbols: `dwarf_attr`; internal dependency `__libdw_find_attr`.
- Dependencies: `libdwP.h` and DIE/CU internals.
- Integration role: base attribute lookup primitive used by most higher-level accessors.
- Risks: caller gets a filled `result->cu` even on miss; absence is indicated by `NULL` return.
- Study notes: thin wrapper; most interesting logic lives in `__libdw_find_attr` in `dwarf_child.c`.

## `sources/elfutils/libdw/dwarf_attr_integrate.c`
- Purpose: attribute lookup with limited integration through `DW_AT_abstract_origin`, `DW_AT_specification`, and split-CU skeleton fallback.
- Important symbols: `dwarf_attr_integrate`.
- Dependencies: `dwarf_attr`, `dwarf_formref_die`, `__libdw_find_split_unit`.
- Integration role: canonical accessor for user-visible semantics where attributes may be inherited or indirect.
- Risks: hardcoded chain depth limit `16`; cyclic or very deep metadata chains truncate silently to failure.
- Study notes: split compile units only fall back to the skeleton for CU DIEs, not arbitrary DIEs.

## `sources/elfutils/libdw/dwarf_begin.c`
- Purpose: opens a DWARF handle from a file descriptor.
- Important symbols: `dwarf_begin`.
- Dependencies: libelf initialization and `elf_begin`; `dwarf_begin_elf` for real parsing; `fstat`/`errno` for error classification.
- Integration role: public entry point bridging file descriptors to `Dwarf *`.
- Risks: only regular files are accepted for mapped read path; write/rw modes are passed through but actual write support is not implemented later.
- Study notes: explicitly calls `elf_version(EV_CURRENT)` to protect libdw’s assumptions about libelf state.

## `sources/elfutils/libdw/dwarf_begin_elf.c`
- Purpose: opens/parses DWARF sections from an existing `Elf *`, including plain, split-DWO, GNU LTO, compressed, and section-group cases.
- Important symbols: `dwarf_scnnames`, `scn_to_string_section_idx`, `scn_dwarf_type`, `check_section`, `valid_p`, `global_read`, `scngrp_read`, `dwarf_begin_elf`, plus helpers `__libdw_elfpath` and `__libdw_set_debugdir`.
- Dependencies: `libelfP.h`, `libdwP.h`, compression helpers (`elf_compress`, `elf_compress_gnu`), ELF section iteration/header APIs, pthread/lock init, search tree init.
- Integration role: main constructor for populated `Dwarf` contexts and fake CUs for location/address auxiliary sections.
- Risks: section recognition is name-based and preference-ordered; duplicate sections are ignored rather than rejected; fake CU setup assumes default offset sizes/versions for some synthetic contexts; many failure paths manually free partial state.
- Study notes: string sections cache “safe null-terminated prefix length”; `valid_p` requires at least one of `.debug_info`, `.debug_line`, or `.debug_frame`.

## `sources/elfutils/libdw/dwarf_bitoffset.c`
- Purpose: returns `DW_AT_bit_offset`.
- Important symbols: versioned `dwarf_bitoffset`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: small typed accessor.
- Risks: deprecated DWARF attribute still surfaced; same `-1` ambiguity as similar helpers.
- Study notes: no extra validation beyond unsigned extraction.

## `sources/elfutils/libdw/dwarf_bitsize.c`
- Purpose: returns `DW_AT_bit_size`.
- Important symbols: versioned `dwarf_bitsize`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: direct scalar accessor.
- Risks: missing vs invalid data are both `-1`.
- Study notes: structurally identical to `dwarf_bitoffset`/`dwarf_bytesize`.

## `sources/elfutils/libdw/dwarf_bytesize.c`
- Purpose: returns `DW_AT_byte_size`.
- Important symbols: versioned `dwarf_bytesize`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: canonical byte-size accessor used by higher-level routines.
- Risks: no range checking beyond `Dwarf_Word` to `int` cast in caller contexts.
- Study notes: lower-level than `dwarf_aggregate_size`, which synthesizes size when absent.

## `sources/elfutils/libdw/dwarf_cfi_addrframe.c`
- Purpose: public lookup of a computed frame state for a given PC.
- Important symbols: `dwarf_cfi_addrframe`.
- Dependencies: `__libdw_find_fde`, `__libdw_frame_at_address`, CFI cache lock.
- Integration role: top-level consumer API over the internal CFI interpreter.
- Risks: lock only protects FDE lookup, not later interpretation; assumes found FDE remains valid.
- Study notes: translates internal `DWARF_E_*` errors to thread-local errno via `__libdw_seterrno`.

## `sources/elfutils/libdw/dwarf_cfi_end.c`
- Purpose: frees a `Dwarf_CFI` object and its internal caches.
- Important symbols: `dwarf_cfi_end`.
- Dependencies: `__libdw_destroy_frame_cache`.
- Integration role: teardown half of the CFI lifecycle.
- Risks: none visible; idempotent for `NULL`.
- Study notes: always returns `0`, matching other libdw cleanup APIs.

## `sources/elfutils/libdw/dwarf_child.c`
- Purpose: implements low-level attribute scanning (`__libdw_find_attr`) and child DIE navigation (`dwarf_child`).
- Important symbols: sentinel `INVALID`, `__libdw_find_attr`, `dwarf_child`.
- Dependencies: abbreviation decoding via `__libdw_dieabbrev`, form length via `__libdw_form_val_len`, CU bounds, ULEB/SLEB readers.
- Integration role: foundational DIE traversal primitive used throughout libdw.
- Risks: hand-rolled abbrev/value scanning is sensitive to malformed DWARF; special handling of `DW_FORM_indirect` and `DW_FORM_implicit_const` is easy to get wrong; `dwarf_child` treats initial null DIEs as “no children”.
- Study notes: `__libdw_find_attr` can also be used with `INVALID` to skip to the end of attributes and return the next DIE address.

## `sources/elfutils/libdw/dwarf_cu_die.c`
- Purpose: materializes the CU DIE and optionally returns CU header metadata.
- Important symbols: `dwarf_cu_die`.
- Dependencies: `CUDIE(cu)` macro and `Dwarf_CU` layout.
- Integration role: convenient bridge from `Dwarf_CU *` to `Dwarf_Die`.
- Risks: no validation of CU version/type; assumes `cu` is already parsed/valid.
- Study notes: exposes `unit_id8` and `subdie_offset`, which matter for type/split units.

## `sources/elfutils/libdw/dwarf_cu_dwp_section_info.c`
- Purpose: parses DWARF package (`.dwp`) index sections, maps unit signatures/rows, works around >4GB offset truncation, and returns per-unit section offsets/sizes.
- Important symbols: `__libdw_read_package_index`, `__libdw_package_index`, `__libdw_dwp_unit_row`, `__libdw_dwp_section_info`, `__libdw_dwp_find_unit`, `__libdw_dwp_findcu_id`, public `dwarf_cu_dwp_section_info`.
- Dependencies: `libdwP.h`, raw section readers, `__libdw_next_unit`, CU lookup helpers.
- Integration role: core split-DWARF package support for locating debug info/abbrev/etc. per unit.
- Risks: complicated format/version handling (GNU v2 vs DWARF5); relies on practical unit ordering to repair truncated 32-bit offsets; if ordering assumptions fail it silently drops the repaired offset arrays.
- Study notes: section-number remapping normalizes DWARF4 GNU DebugFission and DWARF5 indices into one internal layout.

## `sources/elfutils/libdw/dwarf_cu_getdwarf.c`
- Purpose: returns the owning `Dwarf *` from a `Dwarf_CU *`.
- Important symbols: `dwarf_cu_getdwarf`.
- Dependencies: `libdwP.h`.
- Integration role: trivial ownership accessor.
- Risks: none beyond null propagation.
- Study notes: useful when APIs produce a CU and callers need the underlying context.

## `sources/elfutils/libdw/dwarf_cu_info.c`
- Purpose: reports CU metadata and key DIEs (`cudie`, `subdie`) with version/type validation.
- Important symbols: `dwarf_cu_info`.
- Dependencies: `libdwP.h`, `__libdw_find_split_unit`, `CUDIE`, `SUBDIE`.
- Integration role: richer metadata query than `dwarf_cu_die`, especially for type and skeleton units.
- Risks: only versions 2..5 and expected unit types are accepted for DIE materialization; skeleton split-unit resolution may fail and yields zeroed `subdie`.
- Study notes: `subdie` returns the true type DIE for type units and the associated split CU DIE for skeletons.

## `sources/elfutils/libdw/dwarf_cuoffset.c`
- Purpose: returns a DIE offset relative to the start of its CU payload.
- Important symbols: `dwarf_cuoffset`.
- Dependencies: DIE/CU address pointers.
- Integration role: local-offset counterpart to `dwarf_dieoffset`.
- Risks: returns `(Dwarf_Off)-1l` on null/error.
- Study notes: computed as `die->addr - die->cu->startp`, not absolute section offset.

## `sources/elfutils/libdw/dwarf_decl_column.c`
- Purpose: returns `DW_AT_decl_column`.
- Important symbols: versioned `dwarf_decl_column`.
- Dependencies: shared helper `__libdw_attr_intval`.
- Integration role: declaration-location convenience API.
- Risks: same integer truncation/error semantics as `__libdw_attr_intval`.
- Study notes: thin wrapper only.

## `sources/elfutils/libdw/dwarf_decl_file.c`
- Purpose: resolves `DW_AT_decl_file` to a source filename string.
- Important symbols: versioned `dwarf_decl_file`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`, `dwarf_getsrcfiles`, `CUDIE`.
- Integration role: bridges declaration metadata to line-table file tables.
- Risks: trusts `idx < nfiles`; invalid indices trigger `DWARF_E_INVALID_DWARF`; depends on source file table availability.
- Study notes: returns `files->info[idx].name`, so index 0 behavior depends on how `dwarf_getsrcfiles` populates the table.

## `sources/elfutils/libdw/dwarf_decl_line.c`
- Purpose: returns `DW_AT_decl_line` and provides shared integer-attribute extraction helper.
- Important symbols: versioned `dwarf_decl_line`; internal `__libdw_attr_intval`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: reusable implementation for multiple line/column integer accessors.
- Risks: rejects values above `INT_MAX` as invalid DWARF.
- Study notes: helper abstracts the common “integrated attr + unsigned decode + int narrowing” pattern.

## `sources/elfutils/libdw/dwarf_default_lower_bound.c`
- Purpose: maps language codes to default subrange lower bounds for DWARF5 (`dwarf_default_lower_bound`) and DWARF6 language-name scheme (`dwarf_language_lower_bound`).
- Important symbols: the two public functions and extensive switch tables over `DW_LANG_*` and `DW_LNAME_*`.
- Dependencies: `dwarf.h` language enums, `__libdw_seterrno`.
- Integration role: semantic helper used by array/subrange sizing logic when `DW_AT_lower_bound` is absent.
- Risks: tables must be kept current with evolving language specs; unknown codes are errors, not defaults.
- Study notes: most C-family and modern languages map to `0`, Fortran/Ada/Pascal-like languages to `1`.

## `sources/elfutils/libdw/dwarf_die_addr_die.c`
- Purpose: converts a raw DIE memory address back into a `Dwarf_Die`, searching main, alt, and split debug contexts.
- Important symbols: `dwarf_die_addr_die`.
- Dependencies: `__libdw_findcu_addr`, `dwarf_getalt`, `__libdw_find_split_dbg_addr`.
- Integration role: reverse mapping helper for internal/raw pointer consumers.
- Risks: depends on address belonging to a mapped CU region; if not found, returns zeroed `result`.
- Study notes: unlike offset-based lookups, this is based on actual in-memory section address ranges.

## `sources/elfutils/libdw/dwarf_diecu.c`
- Purpose: returns the CU DIE for an arbitrary DIE and optionally the CU address/offset sizes.
- Important symbols: `dwarf_diecu`.
- Dependencies: `CUDIE`.
- Integration role: quick “parent unit” query.
- Risks: no extra validation beyond null check.
- Study notes: complements `dwarf_cu_die` but starts from a DIE instead of a CU.

## `sources/elfutils/libdw/dwarf_diename.c`
- Purpose: returns the integrated `DW_AT_name` string for a DIE.
- Important symbols: `dwarf_diename`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formstring`.
- Integration role: one of the most common convenience accessors.
- Risks: follows integration chains, so returned name may come from abstract/spec DIEs rather than the immediate DIE.
- Study notes: direct wrapper with no fallback beyond integrated lookup.

## `sources/elfutils/libdw/dwarf_dieoffset.c`
- Purpose: returns a DIE’s absolute section offset.
- Important symbols: `dwarf_dieoffset`.
- Dependencies: DIE/CU address arithmetic.
- Integration role: absolute counterpart to `dwarf_cuoffset`.
- Risks: returns `(Dwarf_Off)-1` on null/error.
- Study notes: computed as CU section start plus intra-CU address delta.

## `sources/elfutils/libdw/dwarf_end.c`
- Purpose: full teardown for a `Dwarf *`, including package indices, CFI caches, CU trees, fake CUs, split/alt/DWP contexts, locks, and memory arenas.
- Important symbols: `dwarf_package_index_free`, `noop_free`, `cu_free`, `dwarf_end`.
- Dependencies: search-tree finalizers, CFI teardown, libelf `elf_end`, mutex/rwlock destruction, recursive `dwarf_end` for alt/split contexts.
- Integration role: central lifecycle cleanup for all resources allocated by `dwarf_begin[_elf]` and later lazy parsing.
- Risks: complex ownership graph; fake CUs and split DWARF share some resources (`fake_addr_cu`); recursive cleanup must avoid double-free, and visible code uses sentinel `(void *)-1` conventions.
- Study notes: `cu_free` is where per-CU abbreviation hashes and split-unit linkage are dismantled.

## `sources/elfutils/libdw/dwarf_entry_breakpoints.c`
- Purpose: finds practical breakpoint locations for entering a function, preferring DWARF prologue-end markers.
- Important symbols: `add_bkpt`, `entrypc_bkpt`, `search_range`, `dwarf_entry_breakpoints`.
- Dependencies: source lines via `dwarf_getsrclines`, address ranges via `dwarf_ranges`, entry PC via `dwarf_entrypc`.
- Integration role: debugger-oriented helper synthesizing user-friendly stop points from line and range metadata.
- Risks: realloc-on-each-breakpoint is simple but inefficient; fallback heuristics (“next line entry in lowest range”) are ad hoc; correctness depends on line table ordering.
- Study notes: uses binary search into `Dwarf_Lines` by address, then scans until `high` for `prologue_end` markers.

## `sources/elfutils/libdw/dwarf_entrypc.c`
- Purpose: returns a function’s entry PC, preferring `DW_AT_entry_pc` and falling back to `dwarf_lowpc`.
- Important symbols: `dwarf_entrypc`.
- Dependencies: `dwarf_attr`, `dwarf_formaddr`, `dwarf_lowpc`.
- Integration role: common code-location accessor feeding higher-level helpers like entry breakpoints.
- Risks: assumes `low_pc` is a meaningful fallback when explicit entry_pc is absent.
- Study notes: unlike many accessors, it intentionally does not use integrated lookup.

## `sources/elfutils/libdw/dwarf_error.c`
- Purpose: thread-local error storage and error-message mapping for libdw.
- Important symbols: `global_error` (`__thread`), `dwarf_errno`, `__libdw_seterrno`, `dwarf_errmsg`, `errmsgs[]`.
- Dependencies: `libdwP.h`, translation macros `N_`/`_`.
- Integration role: global error channel used by essentially every failing helper in this subset.
- Risks: `dwarf_errno()` clears the thread-local error on read; negative `dwarf_errmsg` handling is somewhat nonstandard (`-1` means “last error”).
- Study notes: the message table documents the library’s visible error taxonomy, including newer cases like missing `.debug_addr`/`.debug_str_offsets`.

## `sources/elfutils/libdw/dwarf_filesrc.c`
- Purpose: returns filename and optional metadata from a `Dwarf_Files` table entry.
- Important symbols: `dwarf_filesrc`.
- Dependencies: `libdwP.h` for `Dwarf_Files` layout.
- Integration role: low-level file-table accessor used after `dwarf_getsrcfiles`.
- Risks: returns `NULL` on out-of-range index without setting an error.
- Study notes: exposes `mtime` and `length` directly from cached line-file info.

## `sources/elfutils/libdw/dwarf_formaddr.c`
- Purpose: decodes DWARF address-class attributes, either direct `DW_FORM_addr` or indexed forms through `.debug_addr`.
- Important symbols: internal `__libdw_addrx`; public `dwarf_formaddr`.
- Dependencies: `__libdw_cu_addr_base`, `memory-access` helpers, CU bounds, `.debug_addr` section presence.
- Integration role: canonical attribute-to-address conversion used by many address-based APIs.
- Risks: strict bounds checking on `.debug_addr` base/index; malformed CU bases or missing `.debug_addr` produce hard failure; only address forms are accepted.
- Study notes: indexed forms are treated as true indirections here, whereas `dwarf_formudata` can expose the raw index as a constant.

## `sources/elfutils/libdw/dwarf_formblock.c`
- Purpose: decodes block-valued attributes (`block*`, `exprloc`, and `data16` treated as a block).
- Important symbols: `dwarf_formblock`.
- Dependencies: CU bounds and raw unaligned readers.
- Integration role: base decoder for location expressions and arbitrary block attributes.
- Risks: careful length-vs-end checks are required; malformed sizes yield `DWARF_E_INVALID_DWARF`.
- Study notes: for `DW_FORM_block`/`DW_FORM_exprloc`, `return_block->data` points after the decoded ULEB length field.

## `sources/elfutils/libdw/dwarf_formflag.c`
- Purpose: decodes boolean flag attributes.
- Important symbols: `dwarf_formflag`.
- Dependencies: none beyond `libdwP.h`/`dwarf.h`.
- Integration role: flag-class attribute accessor.
- Risks: only `DW_FORM_flag` and `DW_FORM_flag_present` are accepted.
- Study notes: `DW_FORM_flag_present` is modeled as implicit `true`.

## `sources/elfutils/libdw/dwarf_formref.c`
- Purpose: decodes local reference-form attributes into offsets, with an internal helper reused elsewhere.
- Important symbols: `__libdw_formref`, public deprecated `dwarf_formref`.
- Dependencies: CU bounds, raw readers, LEB decoders.
- Integration role: offset-only half of reference handling; absolute/supplementary/signature references are deferred to `dwarf_formref_die`.
- Risks: several legal DWARF reference forms intentionally error here (`ref_addr`, `ref_sig8`, alt/sup refs), which callers must understand.
- Study notes: returns CU-relative offsets for `ref1/ref2/ref4/ref8/ref_udata`.

## `sources/elfutils/libdw/dwarf_formref_die.c`
- Purpose: resolves reference-form attributes directly to target DIEs, including absolute refs, alt-debug refs, supplementary refs, and signature-based type refs.
- Important symbols: `dwarf_formref_die`.
- Dependencies: `dwarf_getalt`, `dwarf_offdie`, `__libdw_formref`, `Dwarf_Sig8_Hash_find`, `__libdw_intern_next_unit`.
- Integration role: high-level reference resolver used by integrated attribute/type navigation.
- Risks: `DW_FORM_ref_sig8` may trigger full unit scanning if the signature hash is cold; offset interpretation depends on form/version/ref size rules; alt-debuglink absence is a hard failure for alt refs.
- Study notes: for signature refs, result address is synthesized from the matched type unit’s section base plus `subdie_offset`.

## `sources/elfutils/libdw/dwarf_formsdata.c`
- Purpose: decodes signed constant attributes, including `implicit_const`.
- Important symbols: `dwarf_formsdata`.
- Dependencies: CU bounds and signed/unsigned raw readers/LEB decoders.
- Integration role: signed counterpart to `dwarf_formudata`.
- Risks: accepts `DW_FORM_udata` by coercing to signed, which callers must interpret carefully.
- Study notes: `DW_FORM_implicit_const` reads from abbrev data, not DIE payload.

## `sources/elfutils/libdw/dwarf_formstring.c`
- Purpose: resolves string-valued attributes from inline strings, `.debug_str`, `.debug_line_str`, alt-debug string sections, and indexed `strx`/GNU string-index forms.
- Important symbols: `dwarf_formstring`.
- Dependencies: `dwarf_getalt`, `__libdw_read_offset`, `__libdw_cu_str_off_base`, `.debug_str_offsets`, CU bounds.
- Integration role: canonical string decoder for most user-facing name/path APIs.
- Risks: many section/base dependencies can fail independently; offset bounds are validated against a precomputed “null-terminated safe prefix” size, not raw section size.
- Study notes: indexed forms first resolve an index through `.debug_str_offsets`, then return a pointer into `.debug_str` or `.debug_line_str`.

## `sources/elfutils/libdw/dwarf_formudata.c`
- Purpose: decodes unsigned constants and section-offset-class forms; also provides internal `__libdw_formptr` for converting section-pointer attributes into section-relative offsets.
- Important symbols: `__libdw_formptr`, `dwarf_formudata`.
- Dependencies: many section-base helpers (`__libdw_cu_ranges_base`, `.debug_loc*`, `.debug_rnglists`, `.debug_addr`, `.debug_str_offsets`), `dwarf_formudata` recursion for some forms.
- Integration role: one of the most central DWARF form decoders; handles both plain constants and semantic pointer-like attributes.
- Risks: behavior depends on attribute code as well as form, especially for `data4/data8/sec_offset`; split-DWARF GNU DebugFission compatibility path for ranges is subtle; malformed section bases become hard failures.
- Study notes: this function is where form classes are effectively reinterpreted into libdw semantics such as loclist/rnglist/macptr/lineptr/addrptr/stroffsetsptr.

## `sources/elfutils/libdw/dwarf_frame_cfa.c`
- Purpose: exposes a frame’s Canonical Frame Address rule as parsed `Dwarf_Op` instructions.
- Important symbols: `dwarf_frame_cfa`.
- Dependencies: `cfi.h`, expression interning via `__libdw_intern_expression`, cache lock.
- Integration role: consumer-facing bridge from `Dwarf_Frame` state to evaluable CFA description.
- Risks: `cfa_invalid` is deferred until this query, so bogus CFI can remain latent; expression parsing is cached/shared and lock-protected.
- Study notes: offset-form CFAs reuse a prebuilt single `DW_OP_bregx` op stored directly in the frame state.

## `sources/elfutils/libdw/dwarf_frame_info.c`
- Purpose: returns frame coverage range and signal-frame marker, while using the return value as the return-address register number.
- Important symbols: `dwarf_frame_info`.
- Dependencies: `cfi.h` and `fde->cie` internals.
- Integration role: compact metadata query for already-computed frame states.
- Risks: mixed return-channel design is easy to misuse: `-1` signals error, nonnegative return is a register number, while `start/end/signalp` are out-params.
- Study notes: `signalp` comes from CIE augmentation parsing (`'S'`) cached in `struct dwarf_cie`.
