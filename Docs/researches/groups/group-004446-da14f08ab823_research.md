## `sources/bpf-next/tools/perf/builtin-trace.c`
Purpose: implements `perf trace`, covering live tracing, replay from `perf.data`, syscall pretty-printing, optional BPF augmentation, tracepoint handling, page-fault/scheduler extras, and summary/statistics modes.

Important symbols/configuration:
- `struct trace` is the session-wide state holder: event lists, syscall cache, output settings, BTF state, filters, summary knobs, callchain settings, cgroup/uid/pid targeting, and ordered-event buffering.
- `struct syscall_fmt` / `struct syscall_arg_fmt` define syscall-specific argument beautifiers, parsing helpers, masking rules, and metadata like `from_user`, `show_zero`, BTF type cache.
- `struct syscall` caches per-arch syscall metadata from tracefs (`tp_format`, arg count/sizes, aliases, BPF programs, `is_open`, `is_exit`, `use_btf`).
- `struct thread_trace` stores per-thread enter/exit correlation, pending filename substitution, FD-to-path cache, per-thread stats, and dynamic return-value formatter.
- CLI/config plumbing is in `cmd_trace()`, `trace__config()`, and option callbacks such as `trace__parse_events_option`, `trace__parse_summary_mode`, `trace__set_filter_pids_from_option`.

Dependencies:
- Heavy use of perf internals: `evlist`, `evsel`, `machine`, `thread`, `ordered_events`, `parse-events`, callchain and symbol resolution, cgroup targeting, tracepoint format parsing.
- Optional `libbpf`/BTF path for enum/struct decoding and augmented syscall programs.
- Optional `libtraceevent` for generic tracepoint field printing.
- Includes generated and helper beautifiers from `trace/beauty/*`, syscall tables, and augmentation helpers.

Integration role:
- `cmd_trace()` is the builtin entrypoint used by `perf.c`.
- Live mode (`trace__run`) configures events, filters, maps, symbols, workload startup, mmap polling, and shutdown/summary.
- Replay mode (`trace__replay`) reuses the same handlers against recorded data.
- Syscall entry/exit handlers (`trace__sys_enter`, `trace__sys_exit`) are central: they resolve syscall metadata, format arguments/returns, correlate timing, update summaries, and optionally print callchains.
- Generic tracepoints route through `trace__event_handler` plus per-evsel field init.

Risks:
- Very large single translation unit with intertwined CLI, formatting, BPF, filtering, replay, and stats logic; change impact is broad.
- Many heuristics for argument typing (`syscall_arg_fmt__init_array`) and filter expansion; incorrect field/type assumptions can misformat output.
- Augmented-arg handling depends on raw payload layout and alignment; comments note fixed-size/raw-syscall assumptions.
- FD pathname cache validity depends on tracing `close`; code explicitly disables pathname beautification if `close` is not traced.
- BTF paths are best-effort and silently fall back often; output can vary by kernel/BTF availability.

Study notes:
- Read in layers: `cmd_trace` option/setup flow, syscall metadata discovery (`syscall__read_info`), argument formatting (`syscall__scnprintf_args`), then live/replay loops.
- The `syscall_fmts[]` table is the visible syscall-beautifier registry; it is the practical extension point for human-readable syscall output.
- `trace__expand_filter()` is notable: symbolic filter values are converted to numeric values using per-argument `strtoul` resolvers.

## `sources/bpf-next/tools/perf/builtin-version.c`
Purpose: implements `perf version`.

Important symbols/configuration:
- `struct version { bool build_options; }` stores the only local option.
- `version_options[]` adds `--build-options`.
- `library_status()` iterates `supported_features[]` and prints feature availability.

Dependencies:
- `builtin.h` for the command prototype and `supported_features`.
- `util/header.h` for `perf_version_string`.
- `util/debug.h` for global `verbose`.
- parse-options framework from `subcmd`.

Integration role:
- `cmd_version()` is a builtin dispatched by `perf.c`.
- Always prints version string; prints build-feature matrix if `--build-options` or `verbose > 0`.

Risks:
- Minimal; behavior depends on correctness of global `supported_features[]` population elsewhere.

Study notes:
- Good reference for the smallest builtin command pattern in this tree.

## `sources/bpf-next/tools/perf/builtin.h`
Purpose: shared declarations for perf builtin commands and build-feature reporting.

Important symbols/configuration:
- `struct feature_status` describes a feature name, controlling macro, help tip, and whether it is builtin.
- `supported_features[]` and `feature_status__printf()` are exported for version/help/status reporting.
- Declares all builtin command entrypoints such as `cmd_record`, `cmd_trace`, `cmd_version`.

Dependencies:
- None beyond consumers including it.

Integration role:
- Central command interface header used by `perf.c` and individual builtin implementations.

Risks:
- Signature drift here breaks dispatch/build across many commands.

Study notes:
- This file defines the command surface visible to the main dispatcher.

## `sources/bpf-next/tools/perf/check-header_ignore_hunks/lib/list_sort.c`
Purpose: ignore-spec chunk for `check-headers.sh`; this is not a full source file, but a patch hunk pattern describing acceptable divergence from upstream `lib/list_sort.c`.

Important symbols/configuration:
- The chunk adds `u8 count` and a periodic `cmp(priv, b, b)` callback during long tail merges.
- Comment explains intent: allow clients’ `cmp()` to trigger `cond_resched()` periodically even when merge remainder requires no comparisons.

Dependencies:
- Consumed by `check-headers.sh` via `grep -vf` against `diff -u` output.

Integration role:
- Encodes an allowed local perf-side deviation from the kernel copy when ABI/header sync is checked.

Risks:
- Because this is pattern-based diff filtering, mismatched hunk text or upstream churn can cause false failures or accidental masking of nearby changes.

Study notes:
- Treat as maintenance metadata, not executable code in this subset.

## `sources/bpf-next/tools/perf/check-headers.sh`
Purpose: validates that perf’s copied kernel headers/support files stay synchronized with their kernel-source originals, with explicit exceptions.

Important symbols/configuration:
- `FILES`, `SYNC_CHECK_FILES`, `BEAUTY_FILES` enumerate copy sets.
- `check`, `check_2`, `beauty_check` perform `diff` against original paths.
- `check_ignore_some_hunks()` allows file-specific ignore patterns via `tools/perf/check-header_ignore_hunks/...`.
- `FAILURES[]` accumulates mismatches and prints reproducible `diff -u` commands.

Dependencies:
- Assumes a kernel-source style tree (`../../include` check).
- Uses `diff`, `grep`, `wc`, `readlink`, shell arrays, and path conventions under `tools/perf`.

Integration role:
- Maintenance script for vendored headers, syscall tables, and “beauty” input files used by perf code generators.

Risks:
- Uses `eval` to run constructed diff commands.
- Path/layout sensitive; detached tarballs are intentionally skipped.
- Ignore rules can hide real drift if over-broad.

Study notes:
- Good map of which external kernel files perf mirrors and which local copies feed trace beautifier generation.

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-show-cycles.c`
Purpose: example/perf dlfilter plugin that prepends accumulated cycle counts and deltas to each printed sample line.

Important symbols/configuration:
- `cycles[MAX_CPU][MAX_ENTRY]` and `cycles_rpt` track per-CPU totals and last-reported values.
- Fallback hash table `table[TABLESZ]` tracks per-thread counts when CPU is unavailable.
- `event_entry()` classifies events into instruction, branch, or other buckets by event-name prefix.
- `filter_event_early()` accumulates counts from `sample->cyc_cnt`; `filter_event()` prints current totals/deltas.

Dependencies:
- Public plugin ABI header `perf/perf_dlfilter.h`.
- Standard C I/O/string APIs.

Integration role:
- Shared object loaded by `perf --dlfilter`; demonstrates both early and normal filter hooks and the sample ABI.

Risks:
- Fixed `MAX_CPU=4096` and fixed-size open-addressed thread table; thread count is capped at `TABLEMAX`.
- Classification is simple prefix matching; event naming changes affect bucket selection.
- Global mutable state means process-wide, non-reentrant behavior.

Study notes:
- Useful minimal example of stateful dlfilter behavior without using symbol-resolution helpers.

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v0.c`
Purpose: test plugin for the original dlfilter C ABI by embedding a copied v0 header/API contract instead of including the live header.

Important symbols/configuration:
- Local copies of `struct perf_dlfilter_sample`, `perf_dlfilter_al`, and `perf_dlfilter_fns` model the old ABI.
- `start()` parses six `--dlarg` arguments and seeds `struct filter_data`.
- `check_sample`, `check_al`, `check_addr_al`, `check_address_al`, `check_attr`, `check_object_code` validate host-provided callbacks/data.
- `filter_event_early()` / `filter_event()` call `do_checks()` and exercise early filtering behavior.

Dependencies:
- `<linux/perf_event.h>` and `<linux/types.h>` only; avoids depending on current public header layout.
- Requires loader to populate global `perf_dlfilter_fns`.

Integration role:
- Regression/compatibility test artifact for old plugin ABI handling in perf.

Risks:
- Intentionally duplicates ABI structs; if the test’s expected old ABI is wrong, it can produce misleading failures.
- Assumes exact sample values from the surrounding test harness.

Study notes:
- Compare with the v2 file to see ABI evolution points.

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v2.c`
Purpose: same style of compatibility test as v0, but for the v2 dlfilter ABI.

Important symbols/configuration:
- Adds `PERF_DLFILTER_HAS_MACHINE_PID`.
- `struct perf_dlfilter_sample` includes `machine_pid` and `vcpu`.
- `struct perf_dlfilter_al` adds `priv`.
- `struct perf_dlfilter_fns` adds `al_cleanup`.
- Validation flow mirrors v0; `check_address_al()` conditionally invokes `al_cleanup`.

Dependencies:
- Same testing style: copied ABI types plus kernel UAPI headers.

Integration role:
- Ensures perf supports the newer ABI while remaining explicit about optional v2-only callback presence.

Risks:
- Same harness-value assumptions as v0.
- Optional `al_cleanup` means behavior differs by loader implementation; test already guards this.

Study notes:
- The delta from v0 to v2 is fully visible here and in `include/perf/perf_dlfilter.h`.

## `sources/bpf-next/tools/perf/include/perf/perf_dlfilter.h`
Purpose: public C ABI for `perf --dlfilter` shared objects.

Important symbols/configuration:
- `PERF_DLFILTER_HAS_MACHINE_PID` advertises availability of `machine_pid`/`vcpu`.
- `struct perf_dlfilter_sample` is the core sample ABI passed to plugins.
- `struct perf_dlfilter_al` describes resolved symbol/address information; `priv` is explicitly internal/private.
- `struct perf_dlfilter_fns` is the callback table exposed by perf to plugins, including resolution helpers, attribute access, object-code reads, and `al_cleanup`.
- Declares optional plugin entrypoints: `start`, `stop`, `filter_event`, `filter_event_early`, `filter_description`.

Dependencies:
- Kernel perf UAPI (`linux/perf_event.h`) and Linux integer types.

Integration role:
- Contract between perf runtime and out-of-process-compiled plugin `.so` filters.

Risks:
- ABI stability matters; field ordering and size comments are part of compatibility design.
- Plugins must honor `size` fields and optional callback semantics.

Study notes:
- This header is the authoritative live ABI; the test plugins intentionally snapshot earlier revisions.

## `sources/bpf-next/tools/perf/jvmti/jvmti_agent.c`
Purpose: low-level writer for Java JIT metadata in perf jitdump format.

Important symbols/configuration:
- `jvmti_open()` creates a dated cache directory under `JITDUMPDIR`/`HOME`, creates `jit-<pid>.dump`, mmaps it as an executable marker, writes `struct jitheader`, and sets timestamp mode.
- `jvmti_write_code()` appends `JIT_CODE_LOAD` records with symbol name and optional code bytes; uses `flockfile` for thread-safe writes and monotonically increasing `code_generation`.
- `jvmti_write_debug_info()` writes `JIT_CODE_DEBUG_INFO` records with `(addr, line, discrim, filename)` tuples.
- `jvmti_close()` emits `JIT_CODE_CLOSE` and unmaps the marker.
- Timestamp source is selectable via `JITDUMP_USE_ARCH_TIMESTAMP`; x86 uses `rdtsc`, else `clock_gettime(perf_clk_id)`.

Dependencies:
- `../util/jitdump.h` record/layout definitions.
- `/proc/self/exe` ELF header read for `elf_mach`.
- Filesystem and mmap APIs.

Integration role:
- Utility layer called by the higher-level JVMTI agent in `libjvmti.c` to produce perf-consumable JIT metadata.

Risks:
- Error paths around `perf_open_marker_file()` / `fdopen()` do not visibly close every resource before returning.
- `code_generation` is process-global and not persisted.
- Timestamp semantics depend on env/config and architecture support.
- Filename/path generation is sensitive to environment and `PATH_MAX`.

Study notes:
- The executable mmap marker is the key perf integration trick; comments explain why `PROT_EXEC` matters.

## `sources/bpf-next/tools/perf/jvmti/jvmti_agent.h`
Purpose: public internal interface between the JVMTI callback layer and the jitdump writer.

Important symbols/configuration:
- `jvmti_line_info_t` carries PC, line, discriminator, and owning `jmethodID`.
- Declares `jvmti_open`, `jvmti_close`, `jvmti_write_code`, `jvmti_write_debug_info`.
- Wrapped in `extern "C"` for C++ consumers.

Dependencies:
- JVMTI headers and fixed-width integer types.

Integration role:
- Shared header for `jvmti_agent.c` and `libjvmti.c`.

Risks:
- Small and stable; mismatch with jitdump writer or JVMTI callback expectations would break Java profiling integration.

Study notes:
- `jmethodID` retention inside line entries is used later to recover source file names.

## `sources/bpf-next/tools/perf/jvmti/libjvmti.c`
Purpose: actual JVMTI agent entry implementation that subscribes to JVM code-generation events and forwards them to jitdump output.

Important symbols/configuration:
- Global `jvmti_agent` is the opaque writer handle from `jvmti_open()`.
- `compiled_method_load_cb()` handles JIT-compiled methods: extracts optional line mappings/source file names, builds symbol name from class+method+signature, writes debug info then code.
- `code_generated_cb()` handles dynamically generated code without method metadata.
- `Agent_OnLoad()` initializes the writer, acquires JVMTI env, requests capabilities, installs callbacks, and enables events.
- `Agent_OnUnload()` closes the writer.
- Optional line-table extraction is guarded by `HAVE_JVMTI_CMLR` and JVM location format support.

Dependencies:
- JVMTI APIs, optional `jvmticmlr.h`, and `jvmti_agent.h`.
- Uses `warnx`/`errx` for error reporting.

Integration role:
- Buildable as a JVM agent library that emits perf jitdump records so perf can symbolize JITed Java code.

Risks:
- Many allocations and JVMTI deallocations in callback paths; failure handling is partial and callback-time overhead may be nontrivial.
- Symbol name concatenation uses a VLA sized from JVMTI strings.
- Global agent handle and callback-driven writes assume process-global single-agent behavior.

Study notes:
- `get_line_numbers()` only records leaf inlined method frames (`methods[0]`); caller inline stack is explicitly ignored here.

## `sources/bpf-next/tools/perf/perf-archive.sh`
Purpose: archives build-id referenced debug files for later offline `perf report`, optionally bundling `perf.data`; also supports unpacking.

Important symbols/configuration:
- Modes: default archive symbols, `--all` archive symbols plus `perf.data`, `--unpack` restore tarballs.
- Optional `--exclude-buildids <file>` filters out listed build IDs before packaging.
- Uses `perf buildid-list -i <data> --with-hits` to generate a manifest, then tars the referenced build-id tree entries.

Dependencies:
- External `perf` subcommands, `tar`, `find`, `readlink`, `mktemp`, shell regex/process substitution.
- Uses `PERF_BUILDID_DIR` if set, else `~/.debug/`.

Integration role:
- User-facing helper script invoked as `perf archive` via external dashed command resolution.

Risks:
- Unpack path is interactive and can overwrite current-directory files.
- Unquoted variable usage is common.
- Build-id exclusion logic depends on precise `perf buildid-list` output format.

Study notes:
- The manifest stores both `.build-id/...` symlink paths and resolved target paths so the build-id cache structure can be recreated.

## `sources/bpf-next/tools/perf/perf-completion.sh`
Purpose: bash/zsh completion for the `perf` CLI.

Important symbols/configuration:
- Provides compatibility shims for `_get_comp_words_by_ref` and `__ltrim_colon_completions`.
- `__perf_main()` drives completion logic: top-level commands/options, subcommands, event names, pfm events, metrics, and subcommand-specific options.
- Event completion uses `perf list --raw-dump ...`; for non-aarch64 it also reads `/sys/bus/event_source/devices/cpu/events`.
- Handles both bash `complete` and zsh `compdef`.

Dependencies:
- Runtime `perf --list-cmds`, `--list-opts`, `perf list --raw-dump`.
- Shell completion frameworks for bash and zsh.

Integration role:
- Improves shell UX; relies on `perf.c` exposing `--list-cmds`/`--list-opts`.

Risks:
- Shell- and platform-specific behavior, especially around `COMP_WORDBREAKS`, event naming, and zsh emulation.
- Completion correctness depends on `perf` command output stability.

Study notes:
- The script’s event completion reveals intended machine-readable CLI surfaces from `perf.c`.

## `sources/bpf-next/tools/perf/perf-iostat.sh`
Purpose: thin wrapper that maps `perf iostat ...` into `perf stat --iostat...`.

Important symbols/configuration:
- Chooses delimiter `=` or space depending on whether the first argument looks like `list` or a PCI-style identifier regex.

Dependencies:
- External `perf stat`.

Integration role:
- Dispatched as external `perf-iostat` command from `perf.c`.

Risks:
- Very small but argument parsing is heuristic; odd first arguments may get the wrong delimiter.

Study notes:
- Pure compatibility/UI shim, not analysis logic.

## `sources/bpf-next/tools/perf/perf-read-vdso.c`
Purpose: standalone helper that dumps the current process VDSO image to stdout.

Important symbols/configuration:
- `VDSO__MAP_NAME` is fixed to `"[vdso]"`.
- Includes `util/find-map.c` directly to reuse `find_map()` implementation.
- Reads the `[vdso]` mapping range and writes raw bytes to stdout.

Dependencies:
- `find_map()` implementation from perf util tree.
- Standard stdio/string APIs.

Integration role:
- Utility binary/tooling helper for VDSO capture or tests.

Risks:
- Direct inclusion of a `.c` file couples this helper tightly to `find-map.c`.
- No metadata output; consumers must know they are reading a raw ELF image.

Study notes:
- Small example of mapping-based `/proc/self/maps` style extraction.

## `sources/bpf-next/tools/perf/perf-sys.h`
Purpose: tiny syscall wrapper header for `perf_event_open(2)`.

Important symbols/configuration:
- `sys_perf_event_open()` calls `syscall(__NR_perf_event_open, ...)`.
- Forward-declares `struct perf_event_attr`.

Dependencies:
- Linux syscall numbers and basic POSIX headers.

Integration role:
- Shared low-level wrapper for places that need direct kernel perf event creation.

Risks:
- Assumes `__NR_perf_event_open` is available from included headers for the build target.

Study notes:
- Minimal abstraction; perf mostly uses richer helpers elsewhere.

## `sources/bpf-next/tools/perf/perf.c`
Purpose: main `perf` executable entrypoint and command dispatcher.

Important symbols/configuration:
- `commands[]` maps subcommand names to builtin handlers or `NULL` for external dashed commands (`archive`, `iostat`).
- `handle_options()` processes global options before subcommand dispatch: pager, exec/html paths, debugfs/buildid dir, debug settings, list-cmds/list-opts.
- `run_builtin()`, `handle_internal_command()`, and `execv_dashed_external()` implement builtin-first then external fallback dispatch.
- `check_pager_config()` / `check_browser_config()` consult perf config for UI behavior.
- `main()` initializes perf/libsubcmd/libperf, loads config, handles `perf-foo` argv0 form, resolves unknown commands through help suggestions, and loops through dispatch.

Dependencies:
- Builtin command prototypes from `builtin.h`.
- Perf config/debug/UI/helpers, run-command/parse-options/help infra, tracing path/build-id env, libperf print hook.
- `perf-sys.h` is included but not visibly used in this file.

Integration role:
- Central command hub for the entire tool; it is the bridge between CLI UX, config, and subcommand execution model.

Risks:
- Global-option parsing mutates `argv` in place and mixes builtin/external semantics; subtle behavior changes can affect shell completion and subcommand compatibility.
- Command availability is compile-time feature gated with preprocessor conditionals.
- External command fallback depends on PATH and dashed-command naming.

Study notes:
- `--list-cmds` and `--list-opts` are machine-readable surfaces used by the completion script.
- `perf-<cmd>` argv0 aliasing and special `trace` fast path are worth noting.

## `sources/bpf-next/tools/perf/perf.h`
Purpose: small shared perf-wide constants/types header.

Important symbols/configuration:
- `MAX_NR_CPUS` fixed at `4096`.
- `enum perf_affinity` defines affinity scopes: system, node, CPU.

Dependencies:
- None visible.

Integration role:
- Common lightweight definitions included across the perf codebase.

Risks:
- Fixed CPU ceiling may matter for array sizing or validations in consumers.

Study notes:
- Minimal here; most broader perf state/config lives in other headers.
