## `sources/bpf-next/tools/perf/util/demangle-rust-v0.c`
- Purpose: C port of `rustc-demangle` for perf, handling both Rust v0 (`_R...`) and legacy (`_ZN...E`) symbol formats and converting them into printable names.
- Key pieces: `rust_demangle_demangle()` selects style and strips ThinLTO `.llvm.<hex>` suffixes; `parser`/`printer` implement recursive decode with `MAX_DEPTH`; `punycode_decode()`, `display_ident()`, `nibbles_to_string()`, and `printer_print_*()` cover identifiers, constants, types, lifetimes, dyn traits, and backrefs.
- Dependencies/integration: only libc + `demangle-rust-v0.h`; intended as an upstream-synced utility used by perf symbol formatting paths.
- Risks/study notes: unicode helpers are intentionally incomplete, so some printable chars are escaped conservatively; recursion/backref handling is bounded but still complex; header docs mention `MAX_DEPTH` 300 while this file uses 500; output sizing relies on `OVERFLOW_MARGIN` and “print-to-NULL” dry runs to validate syntax.

## `sources/bpf-next/tools/perf/util/demangle-rust-v0.h`
- Purpose: public API for Rust demangling, separating parse (`rust_demangle_demangle`) from render (`rust_demangle_display_demangle`).
- Key pieces: `overflow_status`, `enum demangle_style`, and `struct demangle` store style, mangled slice, original string, and preserved suffix.
- Dependencies/integration: meant to be embedded by perf callers that want to cache parse results before formatting, including alternate Rust-style formatting.
- Risks/study notes: the header exposes `bool` in prototypes but does not include `<stdbool.h>` itself; comments document output-growth and exponential worst-case behavior, which matters for callers choosing buffer limits.

## `sources/bpf-next/tools/perf/util/disasm.c`
- Purpose: core perf disassembly/annotation engine that parses instruction text, attaches operand metadata, selects arch-specific instruction semantics, and drives objdump/LLVM/Capstone/raw backends.
- Key pieces: `arch__find()` caches `struct arch` instances by `(e_machine,e_flags)`; `call__parse`, `jump__parse`, `mov__parse`, `lock__parse`, etc. populate `struct ins_operands`; `disasm_line__new()` builds annotated lines; `symbol__disassemble()` chooses raw/object-code/objdump/LLVM/Capstone flows.
- Dependencies/integration: tightly coupled to `annotate`, `map`, `maps`, `symbol`, `thread`, `dso`, `srcline`, `llvm`, `capstone`, `libbfd`, and subprocess execution via `start_command()`.
- Risks/study notes: parsing is highly backend-format-dependent and arch-specific; `symbol__disassemble_objdump()` builds a shell command string, so quoting/prefix handling is delicate; `arch__find()` has a visible null-deref bug in the failure log path (`result->name` when `result == NULL`); powerpc has special raw-instruction handling that bypasses the generic text parser.

## `sources/bpf-next/tools/perf/util/disasm.h`
- Purpose: shared types and APIs for disassembly, annotation, instruction classification, and arch plug-ins.
- Key pieces: `struct arch` describes objdump syntax and arch callbacks; `struct ins`/`ins_ops` define per-mnemonic parse/print behavior; `struct ins_operands` is a tagged-by-convention union for source/target, locked ops, or jump metadata; `struct annotate_args` carries per-symbol context.
- Dependencies/integration: used by generic code and arch-specific `arch__new_*` implementations, with optional DWARF type-state hooks under `HAVE_LIBDW_SUPPORT`.
- Risks/study notes: `ins_operands` overlays multiple interpretations, so callers must only read fields valid for the chosen `ins_ops`; instruction lookup can lazily associate new ops via `associate_instruction_ops`.

## `sources/bpf-next/tools/perf/util/dlfilter.c`
- Purpose: runtime host for `perf script --dlfilter` plugins, exposing sample/address-resolution helpers to a loaded shared object.
- Key pieces: `perf_dlfilter_fns` exports callbacks like `resolve_ip`, `resolve_addr`, `resolve_address`, `insn`, `srcline`, `attr`, and `object_code`; `dlfilter__open()` loads plugin entry points; `dlfilter__do_filter_event()` marshals `perf_sample` into `perf_dlfilter_sample`.
- Dependencies/integration: depends on `dlopen`/`dlsym`, perf event/sample/address-resolution code, and the ABI in `../include/perf/perf_dlfilter.h`.
- Risks/study notes: backward compatibility is handled by the `size` field and optional `priv` cleanup path; `find_dlfilter()` prefers a local readable basename (`./file`) before exec-path lookup, which is convenient but broadens loading scope; `ctx_valid` gates helper access so plugins cannot safely call back outside active filter hooks.

## `sources/bpf-next/tools/perf/util/dlfilter.h`
- Purpose: internal host-side declaration of the dlfilter lifecycle and per-callback execution context.
- Key pieces: `struct dlfilter` stores plugin handles, exported function pointers, current event/sample/machine context, and cached `perf_dlfilter_*` wrapper structs; inline wrappers dispatch `filter_event` and `filter_event_early`.
- Dependencies/integration: used by perf script/session code to start filters, invoke them per sample, and clean up.
- Risks/study notes: this is not the plugin ABI itself, but the perf-side control object; many fields are transient and valid only during callback execution.

## `sources/bpf-next/tools/perf/util/drm_pmu.c`
- Purpose: synthesizes perf PMUs from DRM fdinfo usage stats so GPU client metrics can be enumerated and sampled like events.
- Key pieces: `struct drm_pmu` owns a `perf_pmu` plus discovered `drm_pmu_event`s; `perf_pmus__read_drm_pmus()` walks `/proc/*/fdinfo`; `drm_pmu__for_each_event()`, `drm_pmu__config_terms()`, and `evsel__drm_pmu_read()` implement enumeration, parser binding, and reads.
- Dependencies/integration: tied to perf PMU/event parsing, `/proc` scanning, `api/io`, thread maps, and DRM fdinfo text conventions documented by the kernel.
- Risks/study notes: reads are text-parsing snapshots, not kernel perf counters; discovery/read cost scales with `/proc` traversal; visible bugs include `drm-total-cycles-*` being classified as `BYTES` instead of `CYCLES`, and `add_drm_pmu()` calling `zfree(&drm)` on an uninitialized local in the type-overflow path.

## `sources/bpf-next/tools/perf/util/drm_pmu.h`
- Purpose: declarations for the DRM pseudo-PMU implementation.
- Key pieces: exposes PMU identification, event enumeration/configuration, global discovery, and evsel open/read hooks.
- Dependencies/integration: plugs into generic perf PMU and event-parser infrastructure via `pmu.h`.
- Risks/study notes: the “open” path is effectively a stub because values are gathered by later `/proc` reads, so callers should not expect kernel perf fd semantics.

## `sources/bpf-next/tools/perf/util/dso.c`
- Purpose: foundational DSO implementation covering naming, build-id and binary-type resolution, namespace-aware path lookup, decompression, cached file IO, ELF machine probing, and symbol byte extraction.
- Key pieces: `dso__read_binary_type_filename()` resolves many debug/symbol source layouts; `__kmod_path__parse()` and decompression helpers classify kernel modules; global `_dso__data_open_lock` plus `dso__data_get_fd()`/`dso__data_read_offset()` implement shared fd caching and page-sized RB-tree data caching; `dso__read_e_machine()` and `dso__read_symbol()` support arch/disassembly code.
- Dependencies/integration: central to `map`, `symbol`, `dsos`, `machine`, `srcline`, `annotate`, optional libbpf/libdw, compression backends, and mount namespace helpers.
- Risks/study notes: concurrency is nontrivial because global fd-cache state and per-DSO state interact; cached writes only mutate the in-memory cache, not the file; temporary decompression files are created under `/tmp`; `binary_type` and `symtab_type` are separate concepts and code paths rely on that distinction.

## `sources/bpf-next/tools/perf/util/dso.h`
- Purpose: master DSO contract, defining object identity, source/binary classifications, cached-data machinery, and the refcounted `struct dso`.
- Key pieces: large enums (`dso_binary_type`, `dso_space_type`, `dso_swap_type`, `dso_load_errno`), `struct dso_id`, `struct dso_data`, `struct dso_cache`, and many inline accessors around the RC-checked `struct dso`.
- Dependencies/integration: shared across most perf subsystems; exposes file-data APIs, module parsing, build-id operations, and symbol-source metadata.
- Risks/study notes: very wide public surface means callers are tightly coupled to DSO internals; comments are important here, especially for the fd-cache contract and the difference between reading from file offsets vs. mapped addresses.

## `sources/bpf-next/tools/perf/util/dsos.c`
- Purpose: manages collections of DSOs as a dynamically-sized, mostly-sorted array optimized for fast iteration plus name/id lookup.
- Key pieces: `dsos__init/exit`, `__dsos__add`, `__dsos__find_by_longname_id`, `dsos__findnew_id`, `dsos__read_build_ids`, `dsos__findnew_module_dso`, and `dsos__find_kernel_dso`.
- Dependencies/integration: built directly on `struct dso`, namespace/build-id helpers, and used by machine/session ownership code.
- Risks/study notes: long-name lookups use sort + `bsearch`, but short-name lookups are linear scans; improving a DSO id can invalidate sort order, so code explicitly marks arrays unsorted; read-lock paths may upgrade to write-lock internally to restore sorting.

## `sources/bpf-next/tools/perf/util/dsos.h`
- Purpose: public declarations for the DSO collection container.
- Key pieces: `struct dsos` holds an rwsem, pointer array, counts, and a `sorted` flag; APIs cover init/exit, add/find/findnew, build-id scanning, iteration, and kernel/module helpers.
- Dependencies/integration: shared by machine- and namespace-level DSO registries.
- Risks/study notes: the header comment says “sorted for O(n) lookup”, but the implementation actually aims for `O(log n)` long-name lookup via `bsearch`; callers still need to consider locking and sort invalidation.

## `sources/bpf-next/tools/perf/util/dump-insn.h`
- Purpose: small interface for raw instruction dumping and unconditional-branch classification.
- Key pieces: `MAXINSN` is fixed at 15, and `struct perf_insn` carries the thread/machine/cpumode/bitness/CPU context plus a 256-byte output buffer.
- Dependencies/integration: intended for arch-specific decoding helpers elsewhere in perf.
- Risks/study notes: the fixed max instruction length matches x86 assumptions and may not generalize to all architectures without external guarding; this header is ABI-light and deliberately minimal.
