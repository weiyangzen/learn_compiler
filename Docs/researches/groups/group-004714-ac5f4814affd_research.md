## `sources/elfutils/libdwfl/relocate.c`
Implements libdwfl’s ET_REL debug-section relocation path: `__libdwfl_reset_sh_addr` clears cached `sh_addr` on relocatable inputs, `__libdwfl_relocate_value` resolves section load addresses via `callbacks->section_address`, `relocate_getsym`/`resolve_symbol` turn relocation symbols into absolute values, and `relocate_section`/`__libdwfl_relocate*` apply `SHT_REL`/`SHT_RELA` entries in place. Key dependencies are libelf `gelf_*`, libdwfl internals, and libebl `ebl_reloc_simple_type`/`ebl_debugscn_p`; notable safeguards are decompression before access and refusing relocations whose raw section buffers overlap mmapped ELF headers, while major limits/risks are that only “simple” relocation encodings are handled, partial mode mutates relocation sections by zeroing/compacting handled entries, and unresolved/common symbols fall back to a best-effort modulelist search.

## `sources/elfutils/libdwfl/segment.c`
Maintains Dwfl’s address-to-segment lookup tables: `__libdwfl_segment_start/end` align ranges, `insert` edits sorted boundary arrays, `lookup` does binary search, `reify_segments` overlays modules onto reported segments, and public `dwfl_addrsegment`/`dwfl_report_segment` expose the mapping. It depends on `Dwfl` internal arrays (`lookup_addr`, `lookup_segndx`, `lookup_module`) and module low/high addresses; study the split/insert logic carefully because table growth invalidates cached module backpointers and the `lookup_module` realloc path can fail after other arrays already grew, leaving callers to recover from partially updated in-memory state.

## `sources/elfutils/libdwfl/zstd.c`
This is a build-time wrapper that compiles `gzip.c` in “ZSTD mode” by defining `ZSTD` first. Integration is entirely through preprocessor reuse, so behavior and risks come from `gzip.c`; the main study note is that zstd support is intentionally implemented as a near-clone of the zlib/bzlib path rather than separate code.

## `sources/elfutils/libdwfl_stacktrace/Makefile.am`
Build script for the experimental `libdwfl_stacktrace` static and PIC archives, exporting `libdwfl_stacktrace.h` and listing tracker/sample sources plus helper `libdwfl_stacktrace_next_prime.c`. It pulls headers from `libelf`, `libebl`, `libdw`, `libdwelf`, and `libdwfl`, emits a manifest file from object names, and is clearly integrated as an internal library (`noinst_LIBRARIES`), not an installed shared object.

## `sources/elfutils/libdwfl_stacktrace/dwflst_process_tracker.c`
Implements `Dwflst_Process_Tracker` lifecycle and Dwfl registration: `dwflst_tracker_begin`, `dwflst_tracker_dwfl_begin`, `dwflst_tracker_find_pid`, and internal add/remove hooks bridge process IDs to shared `Dwfl` sessions and shared cached ELF state. Dependencies are the generated concurrent hash tables and libdwfl internals (`dwfl_begin`, `dwfl_end`, `dwfl->process`, `dwfl->tracker`); biggest risks are tight coupling to hash-table internals during teardown, comments acknowledging incomplete cleanup/replacement semantics, and concurrency assumptions around “invalid” entries rather than deletion.

## `sources/elfutils/libdwfl_stacktrace/dwflst_sample_frame.c`
Adapts a perf-style stack sample into libdwfl’s thread-unwinding interface by faking a one-thread process through `sample_thread_callbacks`; `dwflst_sample_getframes` and `dwflst_perf_sample_getframes` attach state, map registers, compute SP/PC, and call `dwfl_getthread_frames`. It depends on libdwfl attach-state internals, libebl unwind/sample hooks (`ebl_set_initial_registers_sample`, `ebl_sample_sp_pc`, `ebl_sample_perf_regs_mapping`), and libelf section reads; risks include global unsynchronized `default_ebl` caching, TODOs about missing locking across concurrent sample calls, and `elf_memory_read`/sample memory reads relying on module/section resolution for addresses outside the captured stack window.

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_dwfltab.c`
Instantiates the concurrent hash-table template for PID-to-`Dwfl` entries by defining `TYPE`, `NAME`, `ITERATE`, and a `COMPARE` macro, then including `dynamicsizehash_concurrent.c`. Integration is template-based and internal-only; the main study point is comparator semantics, since correctness depends on how the template interprets `COMPARE`, especially with the special `invalid` state.

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_dwfltab.h`
Header-side companion for the Dwfl tracker table template, exposing the generated API by including `dynamicsizehash_concurrent.h` under the same macro configuration. Its main role is to keep `dwflst_tracker_dwfl_info` keyed in a reusable concurrent table; again, comparator polarity is crucial because the macro encodes both “invalid entry” equivalence and PID equality.

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_elftab.c`
Instantiates the concurrent hash-table template for cached ELF entries, keyed by module name plus device/inode checks handled around the table. It depends on `libdwfl_stacktraceP.h` and `dynamicsizehash_concurrent.c`; the notable risk is that the `COMPARE` macro uses raw `strcmp` truthiness plus `dev`/`ino`, so understanding the template’s expected equality convention is essential before trusting collision behavior.

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_elftab.h`
Publishes the generated ELF-cache table API from the concurrent hash template. Compared with the `.c` file, this header uses a simpler `COMPARE` on `module_name` only, so the visible design intent is name-based table lookup with stronger validation done by caller-side `stat` checks; that mismatch is worth studying as an ABI/behavior risk.

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_find_elf.c`
Provides cache lookup/population around `dwfl_linux_proc_find_elf`: it hashes `(module_name, dev, ino)`, validates cached `fd`/mtime, bumps `Elf` references, and exposes `dwflst_module_gettracker` plus `dwflst_tracker_linux_proc_find_elf`. Dependencies include `libelfP.h` for private `Elf->ref_count`, `stat`/`fstat`, the tracker tables, and libdwfl’s Linux proc callback; major risks are deliberate private-struct coupling, direct refcount mutation instead of a public dup/clone API, and collision handling being manual and explicitly incomplete.

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace.h`
Public, explicitly experimental API for multi-process tracking and sample-based unwinding: tracker creation, cached ELF access, PID lookup, Linux proc `find_elf` adapter, generic sample unwinding, perf sample unwinding, and preferred perf register masks. It depends directly on `libdwfl.h` types and documents ownership/lifetime expectations; study notes are that the API is not stable, relies on callers keeping `Elf *` valid across `Dwfl` lifetime, and exposes perf-specific concepts through libebl-backed abstractions.

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktraceP.h`
Internal header that wires the public stacktrace API to libdwfl internals: defines tracker entry payloads, embeds the generated concurrent tables plus rwlocks, and declares add/remove hooks used when `dwfl->process->pid` becomes known or when `dwfl_end()` runs. Dependencies are `libdwflP.h`, the two hash-table headers, and internal `INTDECL` PLT-avoidance macros; integration risk is that this file reaches into `Dwfl` private state, so layout changes in libdwfl directly affect the stacktrace layer.

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace_next_prime.c`
Renames `next_prime` to `__libdwfl_stacktrace_next_prime` and reuses the generic implementation from `../lib/next_prime.c`. Its only purpose is symbol-local helper reuse for the stacktrace hash tables.

## `sources/elfutils/libebl/Makefile.am`
Build script for internal `libebl` static/PIC archives, listing the full backend-dispatch, naming, validation, note-decoding, unwind, and sample-register source set. It includes `libelf`, `libdw`, and `libasm` headers, emits a manifest for object reuse elsewhere, and shows that perf-sample/unwind support (`eblinitreg_sample.c`) is part of core libebl now.

## `sources/elfutils/libebl/ebl-hooks.h`
Defines the backend hook surface for `struct ebl`: relocation queries, naming, note decoding, unwind/register hooks, perf-sample mapping, symbol resolution, and destructor. This is the contract architecture-specific backends must implement or inherit defaults for; integration-wise it is the ABI between generic libebl wrappers and per-machine init functions.

## `sources/elfutils/libebl/ebl_check_special_section.c`
Thin wrapper exposing `ebl->check_special_section` with a null-backend guard. Its role is to let architecture backends whitelist sections that violate generic ELF validation rules.

## `sources/elfutils/libebl/ebl_check_special_symbol.c`
Thin wrapper around `ebl->check_special_symbol`, passing `ebl->elf` plus symbol metadata. It integrates special-machine symbol-value exceptions into generic validators; if `ebl` is null, no special-case allowance is granted.

## `sources/elfutils/libebl/ebl_data_marker_symbol.c`
Delegates detection of backend-specific data-marker symbols such as ARM `$d`. This feeds higher-level symbol interpretation, with a safe false default when no backend is present.

## `sources/elfutils/libebl/eblabicfi.c`
Exposes ABI-specific CFI defaults via `ebl_abi_cfi` and the stored return-address offset via `ebl_ra_offset`. It is part of unwind correctness, bridging generic frame logic to backend-supplied initial register rules.

## `sources/elfutils/libebl/eblauxvinfo.c`
Combines backend-specific auxv decoding with a generic fallback table for common `AT_*` entries and their print formats (`"u"`, `"p"`, `"s"`, `"x"`). Integration is with note/auxv display tools; risk is low, but the generic table only applies when the backend returns 0 (“unknown”).

## `sources/elfutils/libebl/eblbackendname.c`
Returns the backend emulation name or a localized `"No backend"` fallback. It is pure presentation glue over `Ebl::emulation`.

## `sources/elfutils/libebl/eblbsspltp.c`
Delegates whether the backend/file uses a BSS PLT via `ebl->bss_plt_p(ebl->elf)`. This influences PLT/symbol interpretation in higher layers.

## `sources/elfutils/libebl/eblcheckobjattr.c`
Runs backend object-attribute recognition first, then adds a generic GNU fallback for vendor `"gnu"` tag `32` (`compatibility`). It depends on string matching and backend hooks; the fallback is intentionally narrow.

## `sources/elfutils/libebl/eblcheckreloctargettype.c`
Validates relocation target section types by asking the backend first, then permitting a conservative generic set (`PROGBITS`, `NOBITS`, init/fini/preinit arrays, `NOTE`). It is used by ELF validators and relocation-aware tooling.

## `sources/elfutils/libebl/eblclosebackend.c`
Destroys an `Ebl` handle by running the backend destructor, freeing cached perf-reg mapping storage, then freeing the handle itself. Study note: cached perf-reg state is generic libebl-owned memory, so backends must not free it in their own destructors.

## `sources/elfutils/libebl/eblcopyrelocp.c`
Minimal wrapper returning `ebl->copy_reloc_p(reloc)`. Unlike many wrappers, it assumes a non-null backend handle.

## `sources/elfutils/libebl/eblcorenote.c`
Combines backend core-note decoding with one generic fallback for `NT_PLATFORM`, synthesizing a single string item when the desc contains a terminating NUL. It integrates with core-file inspection; the generic path is intentionally small and leaves most note decoding to the backend.

## `sources/elfutils/libebl/eblcorenotetypename.c`
Maps core-note numeric types to names using backend hooks first, then generic `NT_*` tables/switches, otherwise formatting `<unknown>`. This is presentation logic for note dumpers and core analyzers.

## `sources/elfutils/libebl/ebldebugscnp.c`
Delegates “is this a debug section?” to the backend hook with only a `name != NULL` guard. Generic defaults live in `eblopenbackend.c`; this wrapper is the main query used by stripping/relocation logic.

## `sources/elfutils/libebl/ebldwarftoregno.c`
Maps a DWARF register number into a dense internal register index, using a backend hook when present and otherwise leaving it unchanged. It is part of frame/unwind register bookkeeping.

## `sources/elfutils/libebl/ebldynamictagcheck.c`
Validates dynamic tags by combining backend acceptance with a generic whitelist covering standard, GNU, Sun/versioning, and `AUXILIARY`/`FILTER` tags. It is a generic ELF validator helper.

## `sources/elfutils/libebl/ebldynamictagname.c`
Returns symbolic names for dynamic tags using the backend first, then generic standard/GNU/Sun tables, otherwise formatting `<unknown>: %#...`. It depends on `system.h` for localization/macros and is mainly used by dump/diagnostic tools.

## `sources/elfutils/libebl/eblelfclass.c`
Returns `ebl->class`. It is a trivial accessor used by unwind/sample code that needs to know ELFCLASS32 vs ELFCLASS64 without reopening headers.

## `sources/elfutils/libebl/eblelfdata.c`
Returns `ebl->data`, the ELF data encoding. It is another trivial accessor for consumers of backend metadata.

## `sources/elfutils/libebl/eblelfmachine.c`
Returns `ebl->machine`, exposing the selected ELF machine ID. It is used in diagnostics and backend capability checks.

## `sources/elfutils/libebl/eblgotpcreloccheck.c`
Delegates whether a relocation references the GOT PC-relative model (`R_*_GOTPC`-style) through the backend. Null backends safely return false.

## `sources/elfutils/libebl/eblinitreg.c`
Wraps live-thread register initialization: `ebl_set_initial_registers_tid` asserts backend support, `ebl_frame_nregs` reports frame storage size, and `ebl_func_addr_mask` exposes architecture-specific function-address masking. This is core unwind plumbing; the assert documents that callers should only reach the live-register path when the backend advertises unwind support.

## `sources/elfutils/libebl/eblinitreg_sample.c`
Implements sample-based register setup: `ebl_sample_sp_pc` and optional backend overrides, a generic contiguous-array fallback for `ebl_set_initial_registers_sample`, cached perf-mask to regs-mapping translation in `ebl_sample_perf_regs_mapping`, and accessor `ebl_perf_frame_regs_mask`. Dependencies are `struct ebl` cache fields from `libeblP.h`; risks/study notes are the fixed `64`-register fallback assumptions, mutable cached mapping stored per-`Ebl`, and that generic perf mapping is just a linear bit-order expansion when no arch-specific hook exists.

## `sources/elfutils/libebl/eblmachineflagcheck.c`
Delegates machine-flag validation or allows only zero flags when no backend exists. It is generic ELF-header validation glue.

## `sources/elfutils/libebl/eblmachineflagname.c`
Formats machine flag bitsets by repeatedly asking the backend to name and clear bits, then appending unknown residue as hex. Integration depends on backend hook semantics mutating the `flags` out-parameter; that contract is important to understand before changing either side.

## `sources/elfutils/libebl/eblmachinesectionflagcheck.c`
Delegates processor-specific section-flag validation or permits only zero flags without a backend. It is used by ELF section validators.

## `sources/elfutils/libebl/eblnonerelocp.c`
Minimal wrapper returning `ebl->none_reloc_p(reloc)`. Like `ebl_copy_reloc_p`, it assumes a valid backend object.

## `sources/elfutils/libebl/eblnormalizepc.c`
Optionally rewrites an inferior-reported PC into a canonical instruction pointer using the backend hook. This is unwind glue for architectures where raw saved PCs need masking/adjustment.

## `sources/elfutils/libebl/eblobjnote.c`
Large generic object-note pretty-printer layered on top of backend note handling: it decodes `stapsdt`, GNU build attributes, FDO metadata, GNU build IDs/gold version/properties/ABI tags, and otherwise leaves unknown notes alone. Dependencies include libelf translation helpers, libdw byte-order readers, note constants, and ELF header/class metadata; study notes are that this is output-oriented rather than structural parsing, and several branches do detailed length/alignment checks to avoid malformed-note misreads.

## `sources/elfutils/libebl/eblobjnotetypename.c`
Returns object-note type names using backend hooks plus generic handling for `stapsdt`, Go notes, GNU build attributes, FDO notes, `NT_VERSION`, and standard GNU note types. It is paired with `ebl_object_note` for human-readable diagnostics.

## `sources/elfutils/libebl/eblopenbackend.c`
Core backend dispatcher and default-hook provider: it defines the static machine table, allocates/fills `Ebl`, installs default hook implementations in `fill_defaults`, optionally initializes cached perf-reg mapping state, and exports `ebl_openbackend*`. This file is the integration hub between libelf headers, machine-specific `*_init` functions, and all generic wrapper APIs; important study notes are the partially filled class/data metadata for some machines, the deliberate “default backend with matching emulation/machine but no real hooks” fallback, and that generic debug-section recognition and many default behaviors are implemented here.

## `sources/elfutils/libebl/eblosabiname.c`
Returns OS ABI names via backend first, then a generic set of known `ELFOSABI_*` names, otherwise `<unknown>`. It is simple presentation logic.

## `sources/elfutils/libebl/eblreginfo.c`
Thin wrapper around `ebl->register_info`, returning name/set/prefix/bit-width/type metadata for a DWARF register number. It is central for register display and some unwind/UI code.

## `sources/elfutils/libebl/eblrelativerelocp.c`
Minimal wrapper returning `ebl->relative_reloc_p(reloc)`. Like the other simple relocation-property wrappers, it assumes a non-null backend.

## `sources/elfutils/libebl/eblrelocsimpletype.c`
Delegates classification of relocations into simple scalar storage types and add/sub modes. This hook is critical to `libdwfl/relocate.c`, which only applies relocations that libebl can reduce to `ELF_T_{BYTE,HALF,WORD,...}` plus optional add/sub semantics.

## `sources/elfutils/libebl/eblreloctypecheck.c`
Returns whether the backend recognizes a relocation type. It is validator glue and has a false fallback when no backend exists.

## `sources/elfutils/libebl/eblreloctypename.c`
Returns a relocation name from the backend or `"<INVALID RELOC>"` if no generic mapping exists. It is intentionally backend-driven because relocation numbers are machine-specific.

## `sources/elfutils/libebl/eblrelocvaliduse.c`
Delegates whether a relocation is valid for a given file/context via `ebl->reloc_valid_use(ebl->elf, reloc)`. It is used by validators that need file-sensitive relocation legality, not just raw type recognition.

## `sources/elfutils/libebl/eblresolvesym.c`
Optionally resolves a symbol value to a concrete allocated-section address, e.g. for function descriptors. It is a null-safe wrapper over the backend hook and part of higher-level symbol interpretation.

## `sources/elfutils/libebl/eblretval.c`
Exposes backend-provided return-value location expressions for function types. It integrates DWARF DIE inspection with architecture calling-convention knowledge.

## `sources/elfutils/libebl/eblsectionname.c`
Formats section indices into names using backend hooks, special section constants (`UNDEF`, `ABS`, `COMMON`, etc.), caller-supplied `scnnames`, or fallback encodings for OS/proc/reserved ranges. It is generic ELF pretty-printing support.

## `sources/elfutils/libebl/eblsectionstripp.c`
Decides if a section can be stripped, with a special debug-only mode that checks both direct debug-section names and relocation sections targeting debug sections. Dependencies are `ebl_debugscn_p`, libelf section/header lookup, and the `SECTION_STRIP_P` macro; integration-wise this is used by strip/unstrip tooling.

## `sources/elfutils/libebl/eblsectiontypename.c`
Returns section type names from the backend or generic standard/Sun/GNU/LLVM tables, otherwise formatted range-based fallbacks. It is presentation code for ELF diagnostics and dump tools.

## `sources/elfutils/libebl/eblsegmenttypename.c`
Returns program-header segment type names from the backend or generic standard/GNU/Sun tables, otherwise range-based fallbacks. It is the segment analogue of `ebl_section_type_name`.

## `sources/elfutils/libebl/eblstother.c`
Validates `st_other` bits by allowing pure visibility encodings and otherwise deferring non-visibility bits to the backend. This bridges generic ELF symbol rules with architecture-specific `st_other` extensions.

## `sources/elfutils/libebl/eblsymbolbindingname.c`
Formats symbol binding names using a hook/fallback scheme for standard, processor, GNU unique, and OS-specific bindings. Study note: the first backend call is to `symbol_type_name`, not `symbol_binding_name`, which is visibly suspicious and worth verifying against expected behavior.

## `sources/elfutils/libebl/eblsymboltypename.c`
Returns symbol type names via backend or generic standard/GNU IFUNC/processor/OS-specific fallbacks. It is standard presentation logic keyed by `EI_OSABI` for GNU extensions.

## `sources/elfutils/libebl/eblsysvhashentrysize.c`
Returns `ebl->sysvhash_entrysize`, which defaults to `sizeof(Elf32_Word)` in `fill_defaults` but can be backend-tuned. This is a small ABI-detail accessor for hash-table parsing.

## `sources/elfutils/libebl/eblunwind.c`
Calls the backend’s fallback unwinder when DWARF CFI is insufficient, passing register-set, register-get, and memory-read callbacks plus a signal-frame flag. It is a null-safe bridge into architecture-specific unwinding heuristics.

## `sources/elfutils/libebl/libebl.h`
Public-but-explicitly unsupported libebl interface describing backend opening, metadata accessors, naming/validation APIs, note/auxv decoding, unwind hooks, sample-register interfaces, and symbol/section helpers. It is the central contract consumed by libdwfl/libelf-adjacent code; key study points are the non-stable ABI warning, pervasive dependence on backend hook availability, and newly surfaced perf-sample helpers (`ebl_set_initial_registers_sample`, `ebl_sample_perf_regs_mapping`, `ebl_perf_frame_regs_mask`).

## `sources/elfutils/libebl/libeblP.h`
Internal definition of `struct ebl`, embedding all hook pointers from `ebl-hooks.h` plus cached perf-reg mapping fields, frame/unwind metadata, function-address masking, and function-descriptor support state. This file is the real backend ABI for machine init functions; changes here directly affect every `*_init` implementation and generic wrappers.

## `sources/elfutils/libelf/Makefile.am`
Build script for `libelf`: produces static/PIC archives plus the shared `libelf.so`, installs public headers, links against `libeu`, `zlib`, optional `zstd`, and pthreads, and defines an internal test `gelf_fsize_check`. Integration notes are the manifest generation for object reuse, explicit linker version-script usage, and shared-library symlink/install rules.

## `sources/elfutils/libelf/abstract.h`
Macro-based abstract schema for ELF component layouts (`Ehdr`, `Phdr`, `Shdr`, `Sym`, `Rel[a]`, notes, dyn, versioning, syminfo, move, auxv, compression headers). It is foundational code-generation/configuration source for fsize/xlate routines; study it as the single declarative place where field order, scalar types, and per-field translation behavior are specified.

## `sources/elfutils/libelf/chdr_xlate.h`
Implements full-section translation helpers for compressed sections by memmoving the entire payload and endian-translating only the leading `Elf{32,64}_Chdr`. Its role is narrow but ABI-relevant: compressed data bytes are preserved verbatim, only the header is converted.

## `sources/elfutils/libelf/common.h`
Shared low-level helpers for libelf: `determine_kind` identifies archive vs ELF buffers, `allocate_elf` initializes descriptors and locks, recursive child lock helpers walk archive members, `CONVERT`/`CONVERT_TO` endian-swap macros operate in place, and `MY_ELFDATA` reflects host endianness. This is central infrastructure for descriptor lifetime, locking, and byte-order handling; study notes are that refcounts and locks are initialized here and archive child locking is explicitly recursive.

## `sources/elfutils/libelf/dl-hash.h`
Contains an optimized inline implementation of the standard ELF hash algorithm (`_dl_elf_hash`) derived from glibc. It is a small but ABI-relevant primitive reused for symbol/name hashing, with the usual ELF-hash high-nibble fold optimized by hoisting the final mask out of the loop.
