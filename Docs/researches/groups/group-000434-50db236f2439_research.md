## `sources/binutils-gdb/gold/i386.cc`
Purpose: x86 32-bit ELF target backend for `gold`. This file owns i386-specific GOT/PLT construction, relocation scanning/application, TLS relaxation, split-stack patching, target metadata registration, and target selector instantiation for both `EM_386` and `EM_IAMCU`.

Important symbols/configuration:
- `Output_data_got_plt_i386` writes the reserved `.got.plt` header words; first word is `.dynamic`/`PT_DYNAMIC` address, next two are zero.
- `Output_data_plt_i386` is the PLT core abstraction. It creates `.rel.plt`, tracks regular vs `R_386_IRELATIVE` entries, allocates associated GOT slots, emits PLT bytes, and records local/global `STT_GNU_IFUNC` metadata.
- `Output_data_plt_i386_standard`, `..._exec`, `..._dyn` provide the concrete PLT encodings for non-PIC vs PIC outputs and `.eh_frame` data for PLT unwind support.
- `Target_i386` is the main backend type (`Sized_target<32, false>`). Key state includes `.got`, `.plt`, `.got.plt`, `.got` area for TLSDESC, `.rel.dyn`, `.rel.plt`, IRELATIVE relocs, copy reloc tracker, TLS module-index GOT offset, `_GLOBAL_OFFSET_TABLE_`, and `_TLS_MODULE_BASE_` definition state.
- `Target_i386::i386_info` and `Target_iamcu::iamcu_info` define ABI-facing defaults: machine id, default dynamic linker path, segment/page sizes, entry symbol, unwind section type, code fill support, etc.
- `Got_type` enum is ABI-relevant for incremental links; comment explicitly warns not to renumber without changing `.gnu_incremental_inputs` versioning.

Dependencies:
- Core gold abstractions: `Layout`, `Symbol_table`, `Output_section[_data]`, `Output_data_got`, `Output_data_reloc`, `Relocate_info`, `Sized_relobj_file`, `Copy_relocs`, `Target_selector`.
- ELF/TLS machinery: `elfcpp` relocation/symbol constants and encoders, `tls.h` optimization helpers/checkers, DWARF constants for PLT unwind info.
- Global configuration via `parameters->options()` heavily shapes behavior: PIC/shared/executable/static link, `-z now`, combreloc, unwind info emission, incremental update, split-stack adjust size, etc.

Integration role:
- During scan (`gc_process_relocs`, `scan_relocs`), `Scan::local/global` classify i386 relocation kinds and decide whether to allocate GOT/PLT entries, emit `.rel.dyn`/`.rel.plt` relocs, define TLS helper symbols, or report unsupported cases.
- During relocation (`relocate_section`), `Relocate` applies static relocations, suppresses them when addends must stay for dynamic relocations, rewrites instruction streams for TLS GD/LD/IE/LE relaxations, and switches symbol values to PLT addresses when ABI rules require pointer equality across DSOs.
- Section finalization adds target dynamic tags, emits deferred copy relocs, finalizes `_GLOBAL_OFFSET_TABLE_` size, and guarantees `__rel_iplt_start/end` for static IFUNC flows.
- Target selectors register the backend with gold’s target discovery.

Risks:
- TLS optimization code mutates instruction bytes in place based on exact opcode patterns; malformed or unexpected compiler output triggers diagnostics and could be brittle across toolchain variants.
- IFUNC handling is subtle: PLT/GOT contents, IRELATIVE relocation ordering, and dynsym value overrides are all coordinated for function-pointer equality semantics.
- `.got.plt` / `.rel.plt` ordering matters: comments note TLS_DESC relocs follow jump slots, IRELATIVE follows both; `.rel.dyn` IRELATIVE must trail other dynamic relocs.
- Several code paths depend on output mode distinctions (`shared`, PIE, static, `-z now`), so behavior differs materially across link types.

Study notes:
- The key reading path is `Scan` -> section creators (`got_section`, `make_plt_section`, `rel_dyn_section`) -> `Relocate`.
- The file treats local/global IFUNC, TLS, GOT32/GOT32X relaxation, and copy relocs as the main architecture-specific policy points.
- `do_code_fill` encodes i386-specific NOP/jump padding recipes; `do_calls_non_split` patches known split-stack prologues to redirect to `__morestack_non_split`.

## `sources/binutils-gdb/gold/icf.cc`
Purpose: implementation of Identical Code Folding (ICF) for `gold`. It computes iterative identity hashes for foldable sections, merges sections with identical effective contents/relocations, tracks safe-folding restrictions, and extends identity with exception-handling metadata.

Important symbols/configuration:
- Top-of-file comments document the algorithm choice: “Algorithm I” (start non-identical, iterate to convergence or cutoff) is implemented; “Algorithm II” is discussed but not implemented.
- `preprocess_for_unique_sections` cheaply marks sections/groups unique via CRC32 of raw section contents or cached content strings, reducing later work.
- `get_rel_addend` extracts REL addends from section bytes for merge-section relocation identity.
- `get_section_contents` is the core identity builder. It concatenates:
  - fixed identity: section text plus non-foldable relocation descriptors,
  - iterative identity: relocation targets to foldable sections rewritten through current `kept_section_id`,
  - extra identity ranges from `Icf::extra_identity_list()` such as `.eh_frame` CIE/FDE regions.
- `match_sections` performs one ICF iteration, hashes computed identities, resolves checksum collisions by full string compare, respects alignment (`section_addraligns`), and updates folding chains.
- `is_function_ctor_or_dtor` enforces `--icf=safe` ctor/dtor-only policy using mangled-name checks.
- `Icf::add_ehframe_links` parses `.eh_frame` entries, maps FDEs/CIEs back to referenced foldable sections, and adds those regions as identity dependencies.

Dependencies:
- `Symbol_table` owns the active `Icf` instance and relocation metadata collected earlier.
- `gc.h` integration is explicit: comments state `gc_process_relocs()` populates relocation info even for non-foldable `.eh_frame`.
- `parameters->options()` controls mode: safe folding, iteration cap, printing, `--keep-unique`.
- ELF helpers and utility libs: CRC32 (`xcrc32`), demangling helpers, merge-section/string-section logic via section flags/entsize, relocation target canonicalization through `Target::function_location`.

Integration role:
- `find_identical_sections` walks input objects, filters foldable candidates (`.text`, `.gcc_except_table`, `.gnu.linkonce.t` via header helper), skips garbage-collected sections, applies safe-mode/pointer heuristics, builds section id mappings, harvests `.eh_frame` links, then runs iterative `match_sections`.
- After convergence or iteration cap, it optionally prints status and then “unfolds” any sections named by `--keep-unique`.
- Query helpers `is_section_folded`, `get_folded_section`, `unfold_section` expose the results to the rest of gold.

Risks:
- Algorithm intentionally does not guarantee detection of all equivalences; comments call out missed mutually recursive cases under Algorithm I.
- Safe folding is intentionally conservative and architecture-sensitive; comments warn that PIE/PIC ambiguity on x86-64 limits pointer-based safety reasoning.
- EH-frame preservation depends on successful parsing of `.eh_frame`; parse failure downgrades to warning and may break exception-handling equivalence guarantees.
- Identity strings incorporate section bytes and relocation descriptors directly; correctness depends on earlier relocation metadata capture being complete and ordered consistently.

Study notes:
- The most important state transition is `kept_section_id_`: identities are recomputed against current representatives until no representative changes.
- Recursive self-relocations are normalized to `"R"` so self-recursive functions can still fold.
- Merge-section relocations are handled specially by hashing pointed-to merged data, not just target symbol/section names.

## `sources/binutils-gdb/gold/icf.h`
Purpose: public declaration of gold’s ICF subsystem and its shared data structures.

Important symbols/configuration:
- `class Icf` owns all persistent ICF state:
  - `id_section_`: dense index -> `Section_id`
  - `section_id_`: reverse map
  - `kept_section_id_`: union-like representative map for folded sections
  - `fptr_section_id_`: sections whose function pointers are taken
  - `reloc_info_list_`: relocation metadata keyed by section
  - `extra_identity_list_`: external identity regions, mainly for `.eh_frame`
  - `icf_ready_`: completion flag
- Nested typedefs encode relocation metadata shape:
  - `Sections_reachable_info`
  - `Symbol_info`
  - `Addend_info`
  - `Offset_info`
  - `Reloc_addend_size_info`
  - `Reloc_info`
- Public API:
  - `find_identical_sections`
  - `get_folded_section`
  - `unfold_section`
  - `is_section_folded`
  - `section_has_function_pointers` / `set_section_has_function_pointers`
  - `check_section_for_function_pointers`
  - accessors for relocation/identity maps
- `Extra_identity_info` models “borrowed” identity slices from another section.
- Inline `is_section_foldable_candidate` encodes current candidate policy: `.text*`, `.gcc_except_table*`, `.gnu.linkonce.t*`.

Dependencies:
- Uses `Section_id`, `Section_id_hash`, `Relobj`, `Symbol`, `Target`, `parameters->options()`, and gold unordered containers.
- Includes `elfcpp.h`, `symtab.h`, `object.h`; no implementation logic beyond lightweight inline helpers.

Integration role:
- Serves as the contract between ICF logic, relocation collectors (notably `gc_process_relocs`), and the rest of gold’s link pipeline.
- `check_section_for_function_pointers` centralizes the condition under which relocation scanning should record unsafe function-pointer-taking sections during safe ICF.

Risks:
- `Reloc_info` relies on multiple parallel vectors staying index-aligned; correctness depends on disciplined population elsewhere.
- `unfold_section` only resets the specific section’s representative to itself; callers must understand it does not rebuild equivalence classes globally.
- Candidate filtering is purely prefix-based and intentionally narrow.

Study notes:
- Read this header first to understand the data model, then `icf.cc` for the iteration algorithm.
- `extra_identity_list_` is the key extension point for metadata beyond raw function bytes.

## `sources/binutils-gdb/gold/incremental-dump.cc`
Purpose: standalone debug/test utility for inspecting gold incremental-link metadata from an output file. It decodes `.gnu_incremental_inputs` and related auxiliary sections and prints a human-readable report.

Important symbols/configuration:
- `find_input_containing_global<size, big_endian>` maps a global-symbol-list offset back to its owning input entry and symbol index by scanning object/archive-member inputs.
- `dump_incremental_inputs<size, big_endian>` is the main decoder/printer. It:
  - validates presence/version of incremental metadata,
  - prints stored link command line,
  - dumps input-file records and per-type fields,
  - prints input sections and COMDAT groups,
  - opens ELF `.symtab`/`.strtab`,
  - correlates `.gnu_incremental_symtab` with main symtab globals,
  - prints per-input global symbols and relocation chains,
  - dumps recorded GOT/PLT ownership via `Incremental_got_plt_reader`,
  - prints unused archive symbols.
- `main` is thin: open `Output_file`, call `open_incremental_binary`, dispatch on `parameters->size_and_endianness()` to a template instantiation.

Dependencies:
- Incremental metadata readers from `incremental.h`: `Incremental_inputs_reader`, `Incremental_symtab_reader`, `Incremental_relocs_reader`, `Incremental_got_plt_reader`, `Sized_incremental_binary`.
- ELF parsing helpers from `elfcpp`, plus `Output_file`/gold file IO.
- Compile-time target macros (`HAVE_TARGET_32_LITTLE`, etc.) gate supported instantiations.

Integration role:
- Not part of the link path; this is an offline inspection tool for developers debugging incremental link state and format evolution.
- It exposes ABI-like details of gold’s incremental sections, including symbol chains, reloc backreferences, GOT/PLT descriptors, and input classification.

Risks:
- File header comments explicitly say it is incomplete and format-stability is not guaranteed.
- Many failures call `exit(1)` immediately; this is a diagnostic tool, not a robust library interface.
- The tool hardcodes incremental inputs version `2`; future format changes require updates here.
- It relies on `parameters->size_and_endianness()` for template dispatch, so correct global parameter initialization is assumed.

Study notes:
- Best read as a consumer of the incremental metadata schema: it shows how `.gnu_incremental_inputs`, `.gnu_incremental_symtab`, relocation tables, and GOT/PLT tracking are expected to line up.
- The “Global symbol table” dump is especially useful for understanding the linked-list style mapping from output globals back to contributing input symbols and their dynamic reloc records.
