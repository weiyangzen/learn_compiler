## `sources/mold/src/main.cc`
- Purpose: top-level linker driver for a single target instantiation `MOLD_TARGET`. It detects/validates input file types, loads objects/DSOs/scripts, then executes the full link pipeline from symbol resolution through output-file emission.
- Important symbols/configuration: `mold_main`, `read_input_files`, `read_file`, `detect_machine_type`, `find_library`, `open_library`, `has_lto_obj`, `get_thread_count`. `ReaderContext` state is mutated by linker-style flags such as `--as-needed`, `--whole-archive`, `--Bstatic`, `--push-state`, `-l...`.
- Dependencies: relies heavily on declarations in `mold.h` and pass helpers such as `parse_nonpositional_args`, `resolve_symbols`, `do_lto`, `create_synthetic_sections`, `compute_section_sizes`, `set_osec_offsets`, `copy_chunks`, `write_build_id`. Uses TBB tasking for parallel object/shared-file parsing.
- Integration role: this is the orchestration spine. It sequences input discovery, machine emulation selection/restart (`redo_main`), stateful linker option handling, pruning unreachable inputs, target-specific passes (`ppc64v1_rewrite_opd`, `create_arm_exidx_section`, `rewrite_endbr`), layout convergence, and final output/cleanup/reporting.
- Risks: library deduplication via `visited` is by raw `-l` name only, so repeated `-lfoo` requests in different states are skipped here; correctness depends on surrounding semantics. Many phases assume earlier passes have finalized invariants (“no new files/symbols beyond this point” comments). Late multi-pass layout recalculation (`set_osec_offsets` called repeatedly) is sensitive to hidden size changes.
- Study notes: follow the comments marking phase boundaries; they document the intended data-flow very well. The architecture-specific `if constexpr` branches show where target ABI behavior escapes the generic pipeline.

## `sources/mold/src/mapfile.cc`
- Purpose: implements `--print-map` output generation, including section/member/symbol address reporting.
- Important symbols/configuration: `get_map` builds a concurrent `InputSection* -> vector<Symbol*>` index; `print_map` writes either to stdout or `ctx.arg.Map`.
- Dependencies: uses `Context`, `Chunk`, `OutputSection`, `InputSection`, `ObjectFile`, `Symbol` from `mold.h`; uses TBB `concurrent_hash_map`, `parallel_for_each`, `parallel_for`.
- Integration role: runs after final addresses are known and iterates `ctx.chunks` plus `OutputSection::members` to render map rows. Symbol lists are sorted stably by `Symbol::value` within each input section.
- Risks: output correctness depends on final `ctx.chunks`/member ordering; symbols with no input section are omitted from the per-section map. Parallel string-buffer construction is safe, but order is only preserved because buffers are indexed by member position and emitted sequentially afterward.
- Study notes: this file is a good read to understand the final in-memory/output-section model: `Chunk` is the top-level printable unit, and `OutputSection` owns many `InputSection` members with independent offsets.

## `sources/mold/src/mapped-file-unix.cc`
- Purpose: Unix implementation of file opening and memory mapping for linker inputs.
- Important symbols/configuration: `open_file_impl`, `MappedFile::unmap`, `close_fd`, `reopen_fd`. Mapping uses `mmap(..., PROT_READ | PROT_WRITE, MAP_PRIVATE, ...)`.
- Dependencies: concrete implementation for the `MappedFile` abstraction declared in `mold.h`; uses POSIX `open`, `fstat`, `mmap`, `munmap`, `close`.
- Integration role: backs all input acquisition paths (`open_file`, `must_open_file`, archive slicing, linker scripts, LTO bitcode reads). `slice`/`parent` behavior in `MappedFile` makes unmap ownership important.
- Risks: `open_file_impl` can populate `error` after `fstat`/`mmap` failure but still returns an allocated `MappedFile`; callers rely on `open_file` immediately fataling on non-empty error. `PROT_WRITE` on a private map is intentional for in-place decoding/mutation, but worth remembering when tracing writes.
- Study notes: `MappedFile` lifetime is pool-managed elsewhere; child slices do not own mappings, so `parent` checks in `unmap` are essential.

## `sources/mold/src/mapped-file-win32.cc`
- Purpose: Windows implementation of the same `MappedFile` abstraction.
- Important symbols/configuration: `open_file_impl`, `MappedFile::unmap`, `close_fd`, `reopen_fd`. Uses `CreateFileA`, `CreateFileMapping(..., PAGE_READONLY)`, `MapViewOfFile(..., FILE_MAP_COPY)`.
- Dependencies: Windows HANDLE-based APIs and the `MappedFile` contract from `mold.h`.
- Integration role: provides platform-specific input mapping behavior while preserving the same higher-level `open_file`/`must_open_file` API used throughout the linker.
- Risks: on mapping/setup failure the function may return a partially initialized `MappedFile` plus `error`, again assuming caller fatal-exits. `unmap` closes `fd` only if it still equals a valid HANDLE, so handle-state transitions matter.
- Study notes: the mapping is copy-on-write (`FILE_MAP_COPY`), matching the Unix private writable map semantics.

## `sources/mold/src/mold-wrapper.c`
- Purpose: LD-preload style wrapper that intercepts exec/spawn calls and substitutes mold when the invoked program is a linker (`ld`, `ld.lld`, `ld.gold`, `ld.bfd`, `ld.mold`).
- Important symbols/configuration: `get_mold_path` reads `MOLD_PATH`; `debug_print` gated by `MOLD_WRAPPER_DEBUG`; wrappers for `execvpe`, `execve`, `execl`, `execlp`, `execle`, `execv`, `execvp`, `posix_spawn`, `posix_spawnp`; helper `is_ld`.
- Dependencies: libc `exec*`, `posix_spawn*`, `dlsym(RTLD_NEXT, ...)`, `putenv`, varargs utilities, `alloca`.
- Integration role: external toolchain integration shim, not part of the linker core. It makes existing build systems route linker invocations to mold without changing command lines broadly.
- Risks: `execvpe` resolves `RTLD_NEXT` symbol `"execvp"` rather than `"execvpe"`, then applies `envp` via `putenv`; that mutates process environment and depends on libc symbol behavior. Wrapper correctness depends on basename heuristics in `is_ld`.
- Study notes: useful for understanding deployment strategy: mold can be injected by interposing process-launch functions instead of replacing binaries on disk.

## `sources/mold/src/mold.h`
- Purpose: central header defining the linker’s core types, platform abstractions, target-generic interfaces, and many inline implementations.
- Important symbols/configuration: major types include `Context`, `MappedFile`, `InputFile`, `ObjectFile`, `SharedFile`, `InputSection`, `Chunk`, `OutputSection`, `Symbol`, `MergedSection`, `Thunk`, `ReaderContext`, plus large `Context::arg` option state. Enumerations such as `FileType`, `UnresolvedKind`, `BsymbolicKind`, `CetReportKind`, `ShuffleSectionsKind` drive cross-file behavior.
- Dependencies: pulls in `lib.h`, `elf.h`, TBB concurrency types, OS headers, and declares virtually every pass entry point (`resolve_symbols`, `scan_relocations`, `set_osec_offsets`, etc.) implemented across the repo subset.
- Integration role: this is the ABI of the mold core. Most `.cc` files in the subset depend on it for shared data layout and pass contracts. `Context` acts as the mutable state carrier across the entire link.
- Risks: `Context::arg` is extremely stateful; many passes implicitly depend on earlier mutations. `Symbol::origin` pointer tagging requires 4-byte alignment guarantees and careful type discipline. Numerous inline methods encode subtle ABI behavior (`get_addr`, copy relocations, canonical PLT, TLS rules, `.eh_frame` special-casing), so bugs here propagate widely.
- Study notes: study `Context`, `Symbol`, `InputSection`, and `OutputSection` first. The inline `Symbol::get_addr` logic explains many later relocation/output decisions. Comments are unusually rich and often document ABI rationale, not just mechanics.

## `sources/mold/src/output-chunks.cc`
- Purpose: implements most output-section/chunk construction logic: ELF/program headers, string/symbol tables, GOT/PLT, dynamic relocation packing, merged sections, `.eh_frame`, version sections, notes, compressed sections, and relocatable-output relocation tables.
- Important symbols/configuration: `find_chunk`, `to_phdr_flags`, `create_phdr`, `create_dynamic_section`, `encode_relr`, `encode_android`, `get_abs_rel_kind`, `OutputSection::scan_abs_relocations`, `to_output_esym`, `MergedSection::get_instance/resolve`, `EhFrameSection::construct/copy_buf`, plus many `Chunk` subclass `update_shdr`/`copy_buf` methods.
- Dependencies: depends on almost every major type from `mold.h`, on TBB parallel algorithms, and on target constants/traits (`E::R_*`, `supports_ifunc`, `is_arm32`, `needs_thunk`, etc.).
- Integration role: this is the main “materialization” layer turning resolved/link-analyzed state into ELF file structures and bytes. It bridges abstract linker decisions into concrete section contents, dynamic tags, PHDRs, symtabs, and relocation records.
- Risks: many branches are ABI- and target-sensitive, with subtle differences for ARM32, PPC64, SPARC, RISC-V, LoongArch, x86/x86-64. Layout-sensitive code repeatedly mixes logical addresses and file offsets; errors would be catastrophic. RELR/Android packed relocation encoding and `.eh_frame` reconstruction are especially compact and correctness-critical.
- Study notes: read in clusters rather than linearly: headers/PHDRs, dynamic relocations/GOT-PLT, symbol tables, merged sections, unwind data, versioning. The comments explain why each output artifact exists and what runtime consumer expects.

## `sources/mold/src/output-file-unix.cc`
- Purpose: Unix output-file backend for executable/shared-object/object emission, supporting mmap-based output and a locking variant.
- Important symbols/configuration: `OutputFile<E>::open`, `MemoryMappedOutputFile`, `LockingOutputFile`, helper `open_or_create_file`, `get_umask`. Uses temporary file rename strategy and optional `MADV_HUGEPAGE`.
- Dependencies: `OutputFile` abstraction from `mold.h`, POSIX file APIs, `std::filesystem`, Linux-specific `fstatfs`/`fallocate` optimization.
- Integration role: final sink for bytes produced by `copy_chunks`. It decides between heap-backed output (`MallocOutputFile`) for special files/stdout and mmap-backed temp-file output for regular files.
- Risks: rename-based replacement and `output_tmpfile` globals interact with signal cleanup paths elsewhere. The “reuse existing file by renaming to temp” optimization is platform/FS sensitive. `LockingOutputFile` writes dummy bytes early so stale debug files become unusable until rewritten.
- Study notes: this file shows the operational model for safe/fast output replacement on Unix: write temp file, map it, close/unmap, then atomically rename into place.

## `sources/mold/src/output-file-win32.cc`
- Purpose: Windows output-file backend parallel to the Unix one.
- Important symbols/configuration: `MemoryMappedOutputFile`, `OutputFile<E>::open`, stubbed `LockingOutputFile` that immediately fatals as unsupported.
- Dependencies: Windows file/mapping APIs (`CreateFileA`, `CreateFileMapping`, `MapViewOfFile`, `WriteFile`, `SetFilePointer`) plus shared `OutputFile`/`MallocOutputFile` definitions from `mold.h`.
- Integration role: provides the final write path on Windows, choosing heap-backed output for special files and mapping-backed output for regular disk files.
- Risks: comment explicitly notes missing temp-file strategy; unlike Unix, this backend overwrites directly with `CREATE_ALWAYS`. `LockingOutputFile` is unsupported, so any caller relying on that path must be gated elsewhere.
- Study notes: compare against the Unix backend to spot platform gaps: no atomic rename temp flow, no file-locking implementation, and simpler special-file detection.
