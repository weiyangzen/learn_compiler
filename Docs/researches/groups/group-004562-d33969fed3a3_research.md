## `sources/bpf-next/tools/perf/util/svghelper.c`
- Purpose: stateful SVG renderer for perf timeline views; converts timestamps/CPU topology into positioned `<rect>`, `<line>`, `<text>`, and wakeup markers.
- Important symbols/config: global render state `first_time`, `last_time`, `svg_page_width`, `svg_highlight`, `svg_highlight_name`, `topology_map`, `svgfile`; geometry constants `SLOT_MULT`, `SLOT_HEIGHT`, `MIN_TEXT_SIZE`.
- Dependencies: stdio/file I/O, Linux bitmap helpers, `perf_cpu_map` parsing, `perf_env` sibling topology strings, `/proc/cpuinfo`, and cpufreq sysfs.
- Integration role: used by higher-level perf visualization code to open/close an SVG, draw CPU/process/cstate/pstate regions, legends, and reorder CPU rows using `svg_build_topology_map()`.
- Risks: heavily global and non-reentrant; `time2pixels()` can divide by zero if `last_time == first_time`; `normalize_height()` returns `0.100` for `height >= 0.75`, which looks suspicious relative to the earlier thresholds; `topology_map` allocation has no visible free path; several helpers return pointers to static buffers.
- Study notes: topology remapping is built by parsing NUL-separated sibling strings from `perf_env`; rendering width scales with capture duration; many labels use rotated text and tiny point sizes, so output quality depends on timeline span.

## `sources/bpf-next/tools/perf/util/svghelper.h`
- Purpose: public interface for the SVG helper implementation.
- Important symbols/config: drawing entry points like `open_svg()`, `svg_process()`, `svg_pstate()`, wake/interrupt helpers, `svg_build_topology_map()`, and globals `svg_page_width`, `svg_highlight`, `svg_highlight_name`.
- Dependencies: only `u64` and forward declaration of `struct perf_env`.
- Integration role: lets other perf util code emit SVG timelines without exposing internal render state.
- Risks: API is stateful but the header exposes no lifecycle constraints beyond `open_svg()`/`svg_close()`; callers must know globals affect highlighting and page sizing.
- Study notes: the header matches the implementation closely and is the best index for available visual primitives.

## `sources/bpf-next/tools/perf/util/symbol-elf.c`
- Purpose: full ELF-backed symbol loader for perf, including build-id/debuglink reading, symtab/dynsym loading, PLT synthesis, kernel/kcore handling, and SDT note parsing.
- Important symbols/config: `symsrc__init()`, `dso__load_sym()`, `dso__synthesize_plt_symbols()`, `filename__read_build_id()`, `kcore_copy()`, `kcore_extract__create()`, `get_sdt_note_list()`, plus many ELF filters/helpers (`elf_sym__is_function`, `elf_section_by_name`, `elf_read_program_header`).
- Dependencies: libelf/gelf, optional libbfd fallback, compression helpers, DSO/map/machine abstractions, kallsyms/module parsing, kernel note formats, temp-file/LZMA handling for `.gnu_debugdata`.
- Integration role: this is the feature-complete backend selected when libelf is available; it populates DSO symbol trees, synthesizes missing PLT entries, validates build-ids, and supports kernel core extraction/copy workflows.
- Risks: large amount of architecture-specific heuristic logic; many silent fallback paths return `0` rather than hard failure; temp-file use in `/tmp` for `.gnu_debugdata`; extensive pointer arithmetic and ELF structure assumptions increase fragility on malformed inputs.
- Study notes: symbol loading separates a “symbols source” from a “runtime source” so file offsets can be derived even when debuginfo differs from the mapped image; kernel handling is special because sections/maps may need remapping and relocation adjustment; x86 PLT and IFUNC logic is a major special case.

## `sources/bpf-next/tools/perf/util/symbol-minimal.c`
- Purpose: reduced symbol/build-id implementation for builds without full libelf support.
- Important symbols/config: minimal `filename__read_build_id()`, `sysfs__read_build_id()`, lightweight `symsrc__init()/destroy()`, `dso__type_fd()`, and many stubbed APIs returning failure/no-op.
- Dependencies: raw ELF header/program-header parsing via `<elf.h>`, endian helpers, file/stat I/O, and the shared `dso`/`symsrc` interfaces.
- Integration role: compatibility backend that can still identify ELF class and extract GNU build-id from PT_NOTE segments, but does not load real symbol tables or maps.
- Risks: intentionally incomplete; `filename__read_debuglink()`, `file__read_maps()`, `kcore_*`, and `filename__has_section()` are unsupported; visible bug in 32-bit swapped PT_NOTE parsing sets `p_filesz` from `p_offset` instead of `p_filesz`, which can break build-id extraction on endian-swapped ELF32.
- Study notes: useful contrast with `symbol-elf.c` because it shows the minimum perf needs to keep DSOs identifiable even without symbol loading.

## `sources/bpf-next/tools/perf/util/symbol.c`
- Purpose: central symbol/DSO orchestration layer: symbol storage, duplicate resolution, name sorting, demangling, kallsyms/vmlinux lookup, kcore map loading, and global symbol configuration init/exit.
- Important symbols/config: global `symbol_conf`, `symbol__new/delete`, `symbols__fixup_end`, `symbols__fixup_duplicate`, `dso__load()`, `dso__load_kallsyms()`, `dso__load_vmlinux()`, `dso__demangle_sym()`, `modules__parse()`, `symbol__init()/exit()`.
- Dependencies: broad integration with DSO/map/machine/nsinfo/build-id/annotation code, demanglers for C++/Rust/OCaml/Java, proc/sysfs access, build-id cache, and optional BFD/libelf backends.
- Integration role: top-level loader/manager that chooses where symbols come from, populates DSO rbtrees, splits kernel/module symbols across maps, and prepares global filters and search paths.
- Risks: large mutable global state and caches; environment-dependent behavior across host/guest/kernel/user cases; many fallback layers can obscure why a particular symbol source was chosen; parsing `/proc/modules` and kallsyms is format-sensitive.
- Study notes: the two main axes are storage/search (`struct symbol` rbtrees plus optional sorted-by-name arrays) and acquisition (`dso__load*` choosing perf map, vmlinux, build-id cache, debuglink, kallsyms, etc.); duplicate resolution prefers non-zero, typed, non-weak, globally bound, less-underscored symbols.

## `sources/bpf-next/tools/perf/util/symbol.h`
- Purpose: public symbol subsystem API and core data structure definitions.
- Important symbols/config: `struct symbol`, `struct ref_reloc_sym`, loader APIs (`dso__load*`, `dso__load_sym`), symbol tree helpers, build-id/debuglink readers, kcore extract/copy interfaces, SDT note structures/constants, and `PERF_ELF_C_READ_MMAP`.
- Dependencies: shared perf utility headers, optional libelf types, ELF constants, and `symbol_conf`.
- Integration role: contract between symbol producers/loaders and all consumers needing lookup, formatting, annotation, or kernel relocation metadata.
- Risks: broad header with many subsystem responsibilities; some APIs are only meaningful when libelf support exists but remain visible generally.
- Study notes: `struct symbol` stores `[start, end)` and packs several state bits (`idle`, `ignore`, `inlined`, `ifunc_alias`), which explains later duplicate-fixup and lookup behavior.

## `sources/bpf-next/tools/perf/util/symbol_conf.h`
- Purpose: declares the global configuration struct controlling symbol loading, filtering, demangling, annotation, display, and addr2line behavior.
- Important symbols/config: `struct symbol_conf` fields such as `try_vmlinux_path`, `ignore_vmlinux_buildid`, `demangle`, `demangle_kernel`, filter lists, `symfs`, `parallelism_filter`, `addr2line_style`, and `time_quantum`.
- Dependencies: bitmap support, `perf.h`, and forward declarations for filter list types.
- Integration role: shared mutable settings object used throughout symbol loading and report formatting code.
- Risks: very wide configuration surface; many booleans imply cross-coupled behavior and order-sensitive initialization.
- Study notes: this header is the reference for which user options can materially change symbol resolution paths.

## `sources/bpf-next/tools/perf/util/symbol_fprintf.c`
- Purpose: small formatting helpers for printing symbols and symbol names with optional offsets.
- Important symbols/config: `symbol__fprintf()`, `__symbol__fprintf_symname_offs()`, `symbol__fprintf_symname()`, `dso__fprintf_symbols_by_name()`.
- Dependencies: `dso`, `map`, and `symbol` APIs plus ELF binding constants.
- Integration role: presentation layer used by reports/CLI output once symbols are already loaded and optionally sorted by name.
- Risks: offset computation depends on whether address is inside symbol end or must be map-adjusted; output semantics assume caller passes coherent `addr_location`.
- Study notes: very little policy here beyond choosing `[unknown]` or raw address formatting when no symbol is available.

## `sources/bpf-next/tools/perf/util/symsrc.h`
- Purpose: defines `struct symsrc`, the container describing one symbol-bearing file/image.
- Important symbols/config: fields for file name/fd/type and, under libelf, open `Elf*`, ELF header, `.opd`, `.symtab`, `.dynsym`, `adjust_symbols`, and `is_64_bit`; APIs `symsrc__init/destroy`, `symsrc__has_symtab`, `symsrc__possibly_runtime`.
- Dependencies: DSO type enum and optional libelf/gelf types.
- Integration role: shared abstraction passed into `dso__load_sym()` so debug info and runtime image can be treated separately.
- Risks: callers must pair init/destroy correctly; semantics differ sharply between full and minimal builds.
- Study notes: the split between symbol source and runtime source is central to later address adjustment logic in `symbol-elf.c`.

## `sources/bpf-next/tools/perf/util/synthetic-events.c`
- Purpose: synthesizes perf metadata/events from live system state and existing perf structures: comm/fork/namespaces, mmaps, modules, CPU/thread maps, stat events, feature records, build-id mmaps, cgroups, schedstat, and generic samples.
- Important symbols/config: `proc_map_timeout`, `perf_tool__process_synth_event()`, `perf_event__synthesize_mmap_events()`, `perf_event__synthesize_threads()`, `perf_event__synthesize_kernel_mmap()`, `perf_event__synthesize_cpu_map()`, `perf_event__synthesize_sample()`, `perf_event__synthesize_features()`, `parse_synth_opt()`.
- Dependencies: nearly every perf runtime subsystem: machines/maps/dsos/evlists/evsels/build-id/session/namespace/cgroup helpers, procfs/sysfs parsing, pthreads, and perf record layout definitions.
- Integration role: builds the synthetic event stream consumed by perf recording/reporting when kernel/user metadata must be reconstructed rather than read directly from a file.
- Risks: extensive live `/proc` parsing with race windows; many size/alignment calculations must match perf ABI exactly; multithreaded thread synthesis increases complexity; behavior depends on capabilities and namespace visibility.
- Study notes: event construction follows perf record wire formats closely, including trailing id samples and aligned variable-length payloads; several paths opportunistically read build-id and embed it into synthesized MMAP2 records.

## `sources/bpf-next/tools/perf/util/synthetic-events.h`
- Purpose: public declarations for synthetic perf event generation.
- Important symbols/config: `enum perf_record_synth`, `perf_event__handler_t`, and prototypes for attribute/build-id/thread/mmap/cgroup/cpu-map/stat/sample/kernel-mmap/feature synthesis helpers.
- Dependencies: perf CPU-map types, many forward declarations, and perf sample/event abstractions.
- Integration role: shared interface used by session/record/report code to request synthetic metadata emission.
- Risks: broad surface area; many functions require correctly preallocated `union perf_event` buffers or matching `sample_type`/`read_format`.
- Study notes: the header makes clear which synthesis paths are optional via build flags, e.g. libbpf or traceevent support.

## `sources/bpf-next/tools/perf/util/syscalltbl.c`
- Purpose: architecture-aware syscall number/name lookup backed by generated tables.
- Important symbols/config: `find_table()`, `syscalltbl__name()`, `syscalltbl__id()`, `syscalltbl__num_idx()`, `syscalltbl__id_at_idx()`, glob iteration helpers, and included generated table `trace/beauty/generated/syscalltbl.c`.
- Dependencies: ELF machine IDs, generated syscall table data, `strglobmatch()`, `bsearch()`.
- Integration role: maps syscall IDs to human-readable names and back for trace/report formatting and glob-based filtering.
- Risks: static last-table cache is unsynchronized; behavior depends entirely on generated table completeness; MIPS-specific `% 1000` normalization is heuristic but intentional.
- Study notes: `EM_SPARCV9` is normalized to `EM_SPARC`, and tables can use `EM_NONE` as a catch-all.

## `sources/bpf-next/tools/perf/util/syscalltbl.h`
- Purpose: public API for syscall table lookup and iteration.
- Important symbols/config: name/id conversion plus sorted-index and glob-match traversal functions.
- Dependencies: none beyond standard integer types from included users.
- Integration role: thin header exposing generated-table lookup services without leaking table internals.
- Risks: no visible error enum; callers interpret `NULL` or `-1`.
- Study notes: the separate indexed iteration API suggests consumers may present sorted syscall lists rather than raw numeric order.

## `sources/bpf-next/tools/perf/util/target.c`
- Purpose: validates target-selection options and resolves user identifiers.
- Important symbols/config: `target__validate()`, `parse_uid()`, `target__strerror()`, and the static `target__error_str[]` table.
- Dependencies: target struct/enum definitions from `target.h`, passwd/NSS APIs, string helpers, and generic errno formatting.
- Integration role: normalizes mutually exclusive command targets before recording/report setup and converts validation outcomes into user-facing messages.
- Risks: validation mutates the input target in place by clearing conflicting selections; it reports only the first override reason while potentially applying multiple mutations; UID lookup uses a fixed 1 KiB NSS buffer.
- Study notes: precedence is explicit: PID/TID overrides CPU and system-wide, BPF overrides CPU/PID/per-thread, and per-thread is disabled if system-wide or CPU targeting is requested.
