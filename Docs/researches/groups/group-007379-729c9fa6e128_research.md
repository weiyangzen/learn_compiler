## `sources/mold/src/elf.cc`

- Purpose: provides `rel_to_string<E>(u32)` specializations that translate relocation type numbers into readable names for each supported ELF target.
- Important symbols: `unknown_type()` formats unknown relocation IDs as hex; `CASE(x)` reduces the large switch boilerplate; big-endian aliases mostly delegate to the corresponding little-endian implementation (`ARM64BE -> ARM64LE`, `RV32BE -> RV64LE`, etc.).
- Dependencies: entirely driven by the target tags and relocation enums declared in [`elf.h`](/home/sansha/Github/learn_compiler/sources/mold/src/elf.h).
- Integration role: used by `operator<<(std::ostream&, const ElfRel<E>&)` in `elf.h`, so diagnostics and logs print relocation mnemonics instead of raw numbers.
- Risks: this table must stay synchronized with the enum lists in `elf.h`; newly added relocation constants silently degrade to `"unknown (0x...)"`; the duplication-heavy structure is easy to miss during ABI updates.
- Study notes: this file is purely diagnostic/inspection logic, not relocation application logic.

## `sources/mold/src/elf.h`

- Purpose: central ELF ABI header for mold. It defines ELF constants, DWARF constants, target descriptors, endian-aware integer aliases, and typed layouts for ELF headers/symbols/relocations/notes/versioning records.
- Important symbols/configuration:
  - `ElfSym`, `ElfShdr`, `ElfEhdr`, `ElfPhdr`, `ElfRel`, `ElfDyn`, versioning structs, `ElfChdr`, `ElfNhdr`.
  - `ElfRel` is heavily specialized by endianness, bitness, and REL vs RELA format; SPARC64 and SH4 have bespoke layouts/semantics.
  - Machine descriptor structs (`X86_64`, `I386`, `ARM64LE`, `RV64LE`, etc.) encode per-target constants such as `e_machine`, page size, PLT sizes, trap bytes, canonical relocation kinds, and `R_FUNCALL`.
  - Concepts like `is_riscv`, `supports_ifunc`, `needs_thunk` enable target-specific template dispatch.
- Dependencies: relies on `../lib/integers.h` for packed endian-aware integer wrappers; the rest of the codebase consumes these definitions as the on-disk ABI contract.
- Integration role: foundational type layer for object parsing, relocation scanning/writing, DWARF parsing, symbol table emission, and target selection.
- Risks:
  - layout correctness depends on packed integer wrappers and host-side bitfield interpretation (`__LITTLE_ENDIAN__` branches in `ElfSym`);
  - enum lists must remain ABI-accurate across architectures;
  - special REL/RELA and SH4/SPARC64 exceptions are easy places for subtle format regressions.
- Study notes: this is the file to read first for target capabilities and relocation taxonomy.

## `sources/mold/src/entry.cc`

- Purpose: program entrypoint and version string definition.
- Important symbols/configuration:
  - `mold::mold_version` is compiled from `MOLD_VERSION` and optional `MOLD_GIT_HASH`, always advertising GNU ld compatibility.
  - `main()` conditionally configures mimalloc and then dispatches to `mold::mold_main<mold::MOLD_FIRST_TARGET>`.
- Dependencies: `config.h`, `mold.h`, `mold-git-hash.h`, and optional mimalloc headers under `MOLD_USE_MIMALLOC` / `MOLD_USE_SYSTEM_MIMALLOC`.
- Integration role: the one TU that intentionally includes `mimalloc-new-delete.h` when using system mimalloc, because global `new/delete` override must happen once.
- Risks: compile-time macro combinations change allocator behavior; mimalloc warning suppression is global; the “include only in one source file” comment is an important build constraint.
- Study notes: runtime logic here is minimal; most behavior is selected at compile time.

## `sources/mold/src/error.cc`

- Purpose: implements templated fatal/error/warning emitters for the active target.
- Important symbols/configuration:
  - prefix strings for mono vs ANSI-colored diagnostics;
  - `Fatal<E>` prefixes output and in the destructor emits, runs `cleanup()`, then `_exit(1)`;
  - `Error<E>` either marks `ctx.has_error` or downgrades to warning under `noinhibit_exec`;
  - `Warn<E>` respects `suppress_warnings` and upgrades to error under `fatal_warnings`.
- Dependencies: `mold.h` for `Context`, output helper types, and `cleanup()`.
- Integration role: central policy point for command-line diagnostic behavior.
- Risks: `Fatal` does real work in a destructor and terminates with `_exit`, so stack unwinding and normal shutdown do not happen; behavior is sensitive to `ctx.arg.*` flags.
- Study notes: only `MOLD_TARGET` is explicitly instantiated here.

## `sources/mold/src/filetype.cc`

- Purpose: classifies mapped inputs as ELF object/DSO, GCC LTO object, archive, thin archive, linker script text, LLVM bitcode, empty, or unknown, and derives machine type strings.
- Important symbols/configuration:
  - `is_text_file()` is a lightweight heuristic used only after stronger magic checks.
  - `is_gcc_lto_obj<E>()` recognizes FAT LTO by `.gnu.lto_.symtab.*` and slim LTO by `__gnu_lto_*` common symbols.
  - `get_file_type()` uses ELF magic plus `EI_DATA`, `EI_CLASS`, `e_type`, archive magics, and bitcode magics.
  - `get_elf_type()` maps `e_machine` + endianness/class to mold target names.
  - `get_machine_type()` recurses into archives and linker scripts.
- Dependencies: `mold.h`, `Elf*` types/constants from `elf.h`, archive readers, and `Script`.
- Integration role: front-door dispatch for input handling and linker-script target filtering.
- Risks:
  - direct header/section casting assumes structurally valid files after only shallow checks;
  - the text-file heuristic can misclassify arbitrary printable binaries;
  - machine detection is limited to the explicit `EM_*` cases listed here.
- Study notes: GCC FAT LTO is intentionally treated as regular ELF when the active plugin is LLVMgold.

## `sources/mold/src/gc-sections.cc`

- Purpose: implements `--gc-sections` as a parallel mark-sweep over the relocation graph.
- Important symbols/configuration:
  - `should_keep()` roots retained sections (`SHF_GNU_RETAIN`, notes, init/fini arrays, ctor/dtor/init/fini naming rules, PPC32 `.got2`).
  - `build_start_stop_map()` indexes allocatable C-identifier section names for synthesized `__start_` / `__stop_` handling.
  - `collect_root_set()` seeds roots from non-GC sections, `gc_root` / exported symbols, and `.eh_frame` CIE references.
  - `visit_section()` traverses FDE references, normal relocations, section fragments, `__start_/__stop_` aliases, and ARM `.exidx`.
  - `sweep()` kills unvisited sections and optionally prints them.
- Dependencies: `mold.h`, TBB concurrent containers/parallel loops, `InputSection`, `Symbol`, `SectionFragment`, `CieRecord`, `FdeRecord`.
- Integration role: liveness pruning before layout/output; works in terms of already parsed sections and relocations.
- Risks:
  - traversal correctness depends on relocation/symbol attachment being fully normalized first;
  - `saved_bytes` is never incremented in the reporting path in this snippet, so the summary is currently misleading;
  - `__start_/__stop_` logic only applies to section names that are valid C identifiers.
- Study notes: non-`SHF_ALLOC` sections are marked visited immediately rather than participating in GC.

## `sources/mold/src/gdb-index.cc`

- Purpose: reads relocated DWARF debug sections and emits a `.gdb_index` section for faster GDB symbol/range lookup.
- Important symbols/configuration:
  - DWARF header structs for v2/v5 and 32/64-bit unit encodings.
  - `get_dwarf_kind`, `find_cu_abbrev`, `read_scalar`, `read_debug_range`, `read_rnglist_range`, and `read_address_ranges` form the manual DWARF parser.
  - `read_pubnames()` consumes `.debug_gnu_pubnames` and `.debug_gnu_pubtypes`.
  - `Compunit` holds CU offset/size, address ranges, and name/type pairs.
  - `write_gdb_index()` builds section header v7, CU table, range table, on-disk hash table, and constant pool.
- Dependencies: `mold.h`, TBB, debug buffers exposed through `Context`, `Chunk`/`CompressedSection`, `HyperLogLog`, `ConcurrentMap`.
- Integration role: post-relocation debug index generation; explicitly runs after other debug sections exist in output form.
- Risks:
  - parsing is manual and strict, with many fatal exits for unsupported DWARF versions/forms;
  - correctness depends on relocated `ctx.debug_*` buffers already being available;
  - `.debug_types` is unsupported elsewhere, limiting compatibility.
- Study notes: names are deduplicated with mold’s own hash/sort path, then stored in GDB’s required hash-table format via `gdb_hash()`.

## `sources/mold/src/icf.cc`

- Purpose: implements Identical Code Folding by hashing section contents plus progressively deeper relocation neighborhoods until equivalence classes stabilize.
- Important symbols/configuration:
  - `is_eligible()` gates foldable sections: alloc, non-empty, non-`SHT_NOBITS`, not synthesized `__start_/__stop_` names, plus target- and option-specific rules for executable/data sections.
  - `merge_leaf_nodes()` does early exact merging for sections with no outgoing edges.
  - `compute_digest()` hashes contents, flags, FDE/CIE metadata, relocations, and symbol identity/leader state using `SipHash13_128`.
  - `gather_edges()` builds the section graph; `propagate()` iteratively rehashes from downstream digests; `count_num_classes()` checks convergence.
  - final grouping assigns `leader` sections and sweep kills duplicates.
- Dependencies: `mold.h`, `../lib/siphash.h`, TBB, random-byte source, EH-frame metadata.
- Integration role: size optimization pass after section/relocation normalization and before final emission.
- Risks:
  - equivalence is hash-based; cryptographic hashing makes collisions unlikely but not impossible;
  - behavior depends on careful handling of address-taken sections and option flags like `icf_all` / `ignore_data_address_equality`;
  - convergence logic is heuristic-backed in comments rather than locally proven.
- Study notes: mold keeps a separate base digest (`digests[2]`) and alternates between two working buffers for propagation rounds.

## `sources/mold/src/input-files.cc`

- Purpose: parses ELF object/shared inputs, initializes sections and symbols, handles COMDAT/CREL/mergeable/debug/EH-frame details, resolves symbols, and emits output symtab entries.
- Important symbols/configuration:
  - `get_symbol()` interns global symbol objects in `ctx.symbol_map`; `demangle()` chooses Rust vs C++ demangling.
  - `InputFile` constructor validates ELF magic/size, handles extended section-count/string-table index encodings, and builds `elf_sections`/`shstrtab`.
  - `read_riscv_attributes()` parses `.riscv.attributes`; `decode_crel()` expands experimental `SHT_CREL` relocation tables.
  - `ObjectFile::initialize_sections()` is the main section filter/creation path: COMDAT groups, section-type validation, `.note.GNU-stack`, `.note.gnu.property`, strip/discard behavior, `.llvm_addrsig`, `.eh_frame`, `.debug_*`, `.got2`, `.ARM.exidx`, and relocation attachment.
  - `parse_ehframe()` extracts CIE/FDE records and associates FDEs back to live input sections.
  - `initialize_symbols()`, `resolve_symbols()`, `mark_live_objects()`, and `convert_common_symbols()` implement core symbol-resolution and archive-liveness policy.
  - `SharedFile` handles DSO-specific parsing: SONAME, `DT_NEEDED`, version strings, versioned symbol resolution, alignment/read-only inference, and symtab export.
- Dependencies: `mold.h`, TBB, filesystem/path utilities, ELF/DWARF/version structs from `elf.h`.
- Integration role: this is the main ingestion layer for almost every binary input format mold understands directly.
- Risks:
  - many ABI corner cases are handled manually, including extended indices, COMDAT quirks, CREL decoding, versioned symbols, and mergeable-section symbol rewrites;
  - symbol-ranking comments explicitly describe the chosen priority order as heuristic;
  - large amounts of state are rewritten in place (`symbols`, `sections`, fragment symbols, liveness flags), so pass ordering matters.
- Study notes: the file is especially important for understanding where raw ELF data becomes normalized mold IR.

## `sources/mold/src/input-sections.cc`

- Purpose: implements `InputSection` and `MergeableSection` mechanics: compressed-section handling, relocation policy checks, section copying/relocation application, undefined-symbol diagnostics, CIE equality, and mergeable-fragment splitting.
- Important symbols/configuration:
  - `InputSection` constructor captures section name/contents, computes `sh_size`/alignment, and eagerly uncompresses REL-type inputs (plus SH4 special case) because addends live in section contents.
  - `uncompress()` / `copy_contents_to()` support `ELFCOMPRESS_ZLIB` and `ELFCOMPRESS_ZSTD`.
  - relocation policy helpers `scan_pcrel`, `scan_absrel`, `scan_tlsdesc`, `check_tlsle` encode action-table decisions (`ERROR`, `COPYREL`, `PLT`, `CPLT`) based on output mode and symbol kind.
  - `write_to()` copies raw or relaxed section bytes, then applies alloc/nonalloc relocations.
  - `record_undef_error()` aggregates unresolved-symbol diagnostics with source/function context.
  - `MergeableSection::split_contents()` tokenizes SHF_MERGE sections into null-terminated string fragments or fixed-size records, then hashes them; `resolve_contents()` interns them into the parent merged section.
- Dependencies: `mold.h`, `zlib.h`, `zstd.h`, sanitizer helper `msan_unpoison`, relocation/addend helpers.
- Integration role: bridges raw input-section bytes to relocatable, optimizable units used by GC/ICF and output writing.
- Risks:
  - decompression and merge splitting fail hard on malformed inputs;
  - relocation policy tables centralize important PIC/TLS behavior, so mistakes here have broad consequences;
  - RISC-V/LoongArch relaxed-copy path depends on correct `RelocDelta` bookkeeping.
- Study notes: this file is where mold’s section model starts to diverge from “copy bytes as-is”.

## `sources/mold/src/jobs-unix.cc`

- Purpose: optional per-user global linker-process lock for Unix builds.
- Important symbols/configuration:
  - `acquire_global_lock()` activates only when `MOLD_JOBS=1`;
  - lock path is `$XDG_RUNTIME_DIR/mold-lock` or `/tmp/mold-lock-$USER`;
  - uses `open(..., O_CLOEXEC)` and `lockf(F_LOCK)`.
- Dependencies: libc/POSIX file-locking APIs, `mold.h`.
- Integration role: external resource-throttling feature for build systems that would otherwise oversubscribe mold processes.
- Risks: only the exact string `"1"` enables it; failures to open or lock are silently ignored; it enforces one process, not a general N-job semaphore.
- Study notes: `release_global_lock()` just closes the held fd.

## `sources/mold/src/jobs-win32.cc`

- Purpose: Windows stub for the global-lock feature.
- Important symbols: `acquire_global_lock()` and `release_global_lock()` are empty.
- Dependencies: none beyond namespace placement.
- Integration role: keeps the cross-platform interface consistent while disabling the Unix lock behavior on Windows.
- Risks: no process-throttling equivalent exists here.
- Study notes: intentionally minimal.

## `sources/mold/src/linker-script.cc`

- Purpose: implements a deliberately small linker-script parser, mainly for GNU-style `INPUT`/`GROUP` wrapper scripts such as distro `libc.so` text files, plus version-script and dynamic-list parsing.
- Important symbols/configuration:
  - `Script<E>::tokenize()` handles whitespace, `/* ... */`, `#` comments, quoted strings, and bare tokens.
  - `resolve_path()` supports sysroot-prefixed absolute paths, `=path`, `-lfoo`, relative-to-script lookup, and library search paths; optionally rejects incompatible targets via `get_machine_type()`.
  - `parse_linker_script()` accepts `OUTPUT_FORMAT`, `INPUT`, `GROUP`, `VERSION`, simple `a = b;` defs, and semicolons.
  - version-script helpers populate `ctx.arg.version_definitions`, `ctx.version_patterns`, `ctx.default_version`, and `ctx.arg.defsyms`.
  - `parse_dynamic_list()` reuses the same tokenizer for dynamic-list syntax.
- Dependencies: `mold.h`, filesystem utilities, `get_machine_type`, `read_file`, and `ReaderContext`.
- Integration role: lets normal input-reading treat certain text files as dependency-expanding scripts instead of binaries.
- Risks:
  - parser scope is intentionally narrow and will reject broader GNU ld script syntax;
  - tokenizer does not show escape-sequence handling for quoted strings;
  - target inference in `get_script_output_type()` is hardcoded to a few formats.
- Study notes: diagnostics are fairly user-friendly, with line/column caret reporting from `error()`.

## `sources/mold/src/lto-unix.cc`

- Purpose: Unix-side bridge to GCC/LLVM linker plugins for LTO object claiming, symbol exchange, backend invocation, and produced-object reintegration.
- Important symbols/configuration:
  - global state: `gctx`, `lto_objects`, `phase`, `plugin_symbols`, callback pointers, and `is_gcc_linker_api_v1`.
  - callback implementations cover message reporting, hook registration, symbol exchange (`add_symbols`, `get_symbols_v2/v3`), plugin-produced object ingestion (`add_input_file`), file views, and many stubbed API surface points.
  - `read_lto_object()` claims IR files through `claim_file_hook`, receives `PluginSymbol` data, synthesizes an `ObjectFile` with pseudo ELF symbols, and records COMDAT keys.
  - `run_lto_plugin()` marks which LTO symbols are referenced by regular objects, handles `--wrap` and forced-undefined symbols, passes GCC offload inputs through the plugin, and triggers `all_symbols_read_hook()`.
  - `restart_process()` is a compatibility hack for old plugins lacking v3 symbol APIs.
- Dependencies: `mold.h`, `lto.h`, `dlopen`/`dlsym`, `execv`, TBB, plugin `.so` ABI.
- Integration role: converts compiler IR inputs into regular ELF object files late enough that normal symbol resolution still guides whole-program optimization.
- Risks:
  - plugin interaction is intentionally global and not thread-safe;
  - many linker-plugin callbacks are present only as stubs/no-ops;
  - the restart path is invasive and depends on re-execing mold with internal flags;
  - correctness depends on plugin ABI details matching `lto.h`.
- Study notes: `supports_v3_api()` treats any LLVM plugin and GCC API v1 as “modern enough” to avoid the restart workaround.

## `sources/mold/src/lto-win32.cc`

- Purpose: Windows stub implementation for LTO support.
- Important symbols:
  - `read_lto_object()` immediately fatals with “LTO is not supported on Windows”.
  - `run_lto_plugin()` returns an empty vector; `lto_cleanup()` is a no-op.
- Dependencies: `mold.h`, `lto.h`.
- Integration role: preserves the same templated interface as Unix while explicitly disabling feature support.
- Risks: any Windows build using LTO inputs will fail at parse time.
- Study notes: behavior is intentionally explicit rather than silently ignoring IR inputs.

## `sources/mold/src/lto.h`

- Purpose: local declaration of the GNU gold-style linker plugin ABI types/enums used by mold’s LTO bridge.
- Important symbols/configuration:
  - status/tag/version enums (`PluginStatus`, `PluginTag`, `PluginApiVersion`, `PluginLinkerAPIVersion`);
  - `PluginTagValue`, `PluginInputFile`, `PluginSection`, `PluginSymbol`;
  - symbol classification/resolution enums (`LDPK_*`, `LDPV_*`, `LDST_*`, `LDPR_*`);
  - callback typedefs (`OnloadFn`, `ClaimFileHandler`, `AllSymbolsReadHandler`, etc.).
- Dependencies: `../lib/integers.h`; platform-specific fd type uses `HANDLE` on MinGW and `int` otherwise.
- Integration role: shared ABI contract between `lto-unix.cc`/`lto-win32.cc` and external linker plugins.
- Risks: `PluginSymbol` layout is ABI-sensitive, especially the endian-dependent byte fields and pointer/int unions; any mismatch with the plugin’s expectations will break LTO interop.
- Study notes: this is not mold-internal protocol design; it mirrors an external plugin API.


