## `sources/systemtap/stapdyn/Makefile.in`
- Generated Automake build for the `stapdyn` subdir; it builds `stapdyn` as an installed binary and `dynsdt` as a `noinst` helper, both gated by `HAVE_DYNINST_TRUE`.
- Key configuration comes from substituted Autoconf variables: `DYNINST_CXXFLAGS/LDFLAGS/LIBS`, `debuginfod_*`, `selinux_*`, `PIE*FLAGS`, `Werror_TRUE`, and directory macros embedded via `AM_CPPFLAGS`.
- `stapdyn` links `stapdyn.cxx`, `mutator.cxx`, `mutatee.cxx`, `dynprobe.cxx`, `dynutil.cxx`, `../staputil.cxx`; `dynsdt` links `dynsdt.cxx`, `dynutil.cxx`, `../staputil.cxx`.
- Integration role: this is the concrete build wiring for Dyninst-based SystemTap tooling, including manpage installation (`stapdyn.8`) and regeneration of `../git_version.h` via `git_version.stamp`.
- Important dependency detail: both tools depend on Dyninst (`-ldyninstAPI`, `-lsymtabAPI`), `dl`, `pthread`, and optionally debuginfod; `dynsdt` additionally uses `-lelf`.
- Risks/study notes: this file is generated, so real source-of-truth changes belong in `Makefile.am`; conditional feature toggles mean behavior differs sharply by configure-time environment.

## `sources/systemtap/stapdyn/dynprobe.cxx`
- Purpose: loads Dyninst probe metadata exported by a compiled stap module and converts it into in-memory `dynprobe_target` / `dynprobe_location` structures.
- Core routine is `find_dynprobes(void* module, vector<dynprobe_target>& targets)`, which resolves `stp_dyninst_*` symbols from the module with `set_dlsym`.
- It treats `stp_dyninst_target_count` as the capability probe: if absent, the module is considered to have no Dyninst uprobes.
- Optional compatibility path: `stp_dyninst_probe_flags` is probed non-fatally for post-2.0 modules; missing flags default to `0`.
- `dynprobe_location::validate()` rejects unknown flag bits using `STAPDYN_PROBE_ALL_FLAGS`; `return_p` is derived from `STAPDYN_PROBE_FLAG_RETURN`.
- Integration role: this is the bridge between runtime module ABI (`../runtime/dyninst/stapdyn.h`) and the mutator/mutatee instrumentation logic.
- Risks/study notes: invalid probe target indices are silently skipped; partially missing symbol sets turn into runtime errors; probe paths may be `NULL` and are normalized to empty strings, which later drives “global target” handling.

## `sources/systemtap/stapdyn/dynprobe.h`
- Defines the small ABI-facing data model for discovered probes.
- `dynprobe_location` stores module probe index, code offset, semaphore offset, flags, and precomputed `return_p`.
- `dynprobe_target` groups probe locations by resolved target path; empty path is later used for non-object/global process probes.
- Declares `find_dynprobes()` as the main discovery entrypoint used by the mutator.
- Dependencies are minimal: C integer types plus C++ `string`/`vector`.
- Study note: this header is central because both mutator-side orchestration and mutatee-side injection pass around these structs rather than raw module callbacks.

## `sources/systemtap/stapdyn/dynsdt.cxx`
- Standalone example/testing tool that scans ELF SDT notes in mapped objects and injects Dyninst snippets into discovered probe points.
- `split_sdt_args()` parses the encoded SDT argument string into `(size, expression)` pairs; parsing is permissive and string-based.
- `find_sdt()` uses libelf/GElf to locate `.stapsdt.base`, `.probes`, and `SHT_NOTE` `stapsdt` notes, then converts note addresses into file-relative offsets suitable for Dyninst `fileOffsetToAddr`.
- `instrument_sdt()` resolves a probe offset to `BPatch_point`s, builds a `printf` call snippet, and optionally increments the SDT semaphore via a `BPatch_variableExpr`.
- `main()` validates Dyninst runtime/SELinux setup, creates the target process, scans each `BPatch_object`, instruments all discovered SDT points, then waits for process termination.
- Integration role: not the main `stapdyn` engine, but a concrete consumer of `dynutil` and Dyninst APIs useful for experimentation and ABI understanding.
- Risks/study notes: assumes `printf` exists and `findFunction("printf")` returns at least one result; heavy `warnx` logging suggests debug/demo orientation rather than hardened production behavior.

## `sources/systemtap/stapdyn/dynutil.cxx`
- Shared utility layer for Dyninst tools: runtime library discovery, SELinux diagnostics, exit-status handling, `dlsym` wrappers, and logging/color output.
- `guess_dyninst_rt()` infers `libdyninstAPI_RT.so` from the currently loaded `libdyninstAPI.so` via `dl_iterate_phdr`; `check_dyninst_rt()` validates and exports it through `DYNINST_REWRITER_PATHS`.
- `check_dyninst_sebools()` enforces SELinux prerequisites, especially `deny_ptrace`, `allow_execstack`, and `allow_execmod` for attach mode.
- `check_dyninst_exit()` maps Dyninst termination states to success/failure and emits warnings for signals or ambiguous exits.
- `get_dlsym()` centralizes required/optional symbol lookup semantics and throws `runtime_error` for required failures.
- Logging globals (`stapdyn_log_level`, `stapdyn_suppress_warnings`, `stapdyn_outfile_name`, `color_errors`) back `staplog`, `stapwarn`, `staperror`, `colorize`, and `parse_stap_color`.
- Risks/study notes: `nullstream(NULL)` relies on legacy iostream behavior; environment-variable side effects are essential to correct Dyninst runtime operation; error text in one path reports the wrong env var name when appending fails.

## `sources/systemtap/stapdyn/dynutil.h`
- Public interface for the shared Dyninst utility layer.
- Exposes environment/SELinux checks, process-exit validation, untyped/typed `dlsym` access, and logging/color helpers.
- `set_dlsym` is a template wrapper around `get_dlsym`, using `reinterpret_cast<T*>` to assign typed function pointers.
- Also exports process-wide logging/config globals used by CLI parsing and runtime behavior.
- Dependency note: pulls in `dyninst/BPatch_process.h`, so inclusion couples callers to Dyninst headers.
- Study note: the template wrapper is the standard symbol-resolution idiom throughout `stapdyn`; understanding it is necessary to follow module ABI usage.

## `sources/systemtap/stapdyn/mutatee.cxx`
- Implements per-target-process instrumentation state and operations for the `stapdyn` runtime.
- `get_dwarf_registers()` builds a register snippet vector in architecture-specific DWARF order; the first entry is always `BPatch_originalAddressExpr`.
- `mutatee_freezer` is an RAII helper that temporarily stops a process when Dyninst requires a stopped target for one-time code injection or manipulation.
- `instrument_dynprobe_target()` is the core injector: resolves entry functions in the loaded stap DSO, maps file offsets to addresses/points, handles return probes, inserts snippets, and tracks SDT semaphores.
- Special handling exists for global/process/thread probes via `attached_probes` and `call_utrace_dynprobes()`, and for PowerPC/AArch64 via chunked partial-register calls.
- Lifecycle helpers manage fork inheritance, exec reset, snippet deletion, semaphore decrement, DSO loading, and target function invocation.
- Integration role: this is the concrete per-process executor under the higher-level `mutator`.
- Risks/study notes: architecture-specific register naming is compile-time gated and incomplete outside listed targets; several flows assume Dyninst APIs succeed silently; process.end handling is known imperfect and partly delegated back to `mutator`.

## `sources/systemtap/stapdyn/mutatee.h`
- Declares the `mutatee` class, representing one attached or created target process plus all instrumentation state for it.
- Key members: `BPatch_process*`, injected `stap_dso`, cached register snippets, active snippet handles, semaphore variables, and remembered utrace/global probes.
- Public API covers DSO load/unload, probe instrumentation at object or process scope, fork/exec cleanup, target-side function invocation, signal/stop/continue/terminate controls, and callback handlers.
- Private helpers separate semaphore updates and utrace/global-probe logic from normal object-path instrumentation.
- Integration role: used by `mutator` as the unit of process tracking, especially across forked children.
- Study note: copy/assignment are declared but not implemented, so instances are intentionally noncopyable and expected to live behind `shared_ptr`.

## `sources/systemtap/stapdyn/mutator.cxx`
- Implements the top-level Dyninst session driver: module loading, target creation/attach, callback registration, session init/exit, signal handling, and runtime event loop.
- Global static callback shims (`g_*`) demultiplex Dyninst callbacks to all active `mutator` instances because Dyninst callback registration lacks user context.
- `load()` `dlopen`s the stap module, uses `find_dynprobes()` to discover required instrumentation, and conditionally registers callbacks for library loads, fork, exec, exit, and thread events based on probe flags.
- `create_process()` and `attach_process(pid_t)` create the main `mutatee`, inject the stap DSO, and trigger initial instrumentation; command parsing uses `wordexp`, with fallback to `/bin/sh -c`.
- `run_module_init()` and `run_module_exit()` negotiate between shared-memory-capable modules (`stp_dyninst_shm_*`) and older in-target session init/exit entrypoints.
- `run()` performs main-loop waiting using Dyninst notification FD + `ppoll` on newer versions or blocking `waitForStatusChange()` otherwise, while honoring external signals.
- Risks/study notes: `wordexp` error handling is restrictive; exit probes are run locally in the mutator as a workaround, so context differs from true target execution; signal handling depends on constructor-installed global handlers and a shared mutator list.

## `sources/systemtap/stapdyn/mutator.h`
- Declares the `mutator` orchestration class around `BPatch`, local module ABI access, discovered targets, tracked `mutatee`s, and callback entrypoints.
- Core stored state includes `module`, `module_name`, `modoptions`, `module_shmem`, `targets`, `mutatees`, `target_mutatee`, signal set, and cached `enter_dyninst_utrace_probe`.
- Public methods expose lifecycle (`load`, `run`, `exit_status`), target creation/attach, and Dyninst callback handlers.
- Important dependency: includes runtime Dyninst module ABI header `../runtime/dyninst/stapdyn.h`, so class layout depends on exported probe entrypoints.
- Risk: the header declares `bool attach_process(BPatch_process* process);` but the provided implementation only defines `attach_process(pid_t)`, which is an API/definition mismatch worth verifying elsewhere in the tree.
- Study note: this header is the best quick map of the stapdyn control plane.

## `sources/systemtap/stapdyn/stapdyn.cxx`
- CLI entrypoint for the Dyninst-backed SystemTap loader/runner.
- Parses `-c`, `-x`, `-v`, `-w`, `-o`, `-C`, `-V`, `-h`; module path is the first non-option, remaining arguments become `-G`-style module globals.
- Initializes `color_errors` based on stderr TTY and `TERM`, and prints a combined SystemTap/Dyninst version string using `VERSION`, `DYNINST_*`, and `STAP_EXTENDED_VERSION`.
- Runtime preflight requires `check_dyninst_rt()` and `check_dyninst_sebools(pid != 0)`.
- Main integration is simple: create `mutator`, `load()` the module, optionally `create_process()` or `attach_process()`, then `run()` and return `exit_status()`.
- Risks/study notes: mutually exclusive `-c` and `-x` are enforced, but absence of both is allowed, meaning the session can run with only non-process probes and wait for a signal.

## `sources/systemtap/staplog.c`
- Crash utility extension for recovering SystemTap relay-buffer output from kernel memory or dumps.
- Registers `staplog` and hidden cleanup command `staplog_cleanup` with crash’s extension API.
- Reads `struct rchan` and per-CPU `rchan_buf` state via crash `readmem()` and `MEMBER_OFFSET()` introspection; compatibility path supports an older transport format via `old_format`.
- `setup_global_data()` resolves `_stp_relay_data` in a trace module, discovers whether buffers are global or per-CPU, and caches enough metadata to dump log subbuffers.
- `output_cpu_logs()` iterates ring-buffer subbuffers, strips padding, writes recovered bytes to `cpuN` or `global` files, and optionally dumps a `.may_broken` tail region with `-a`.
- Integration role: binary-tooling support for postmortem/runtime buffer extraction, not part of the Dyninst path.
- Risks/study notes: behavior depends heavily on debug info and assumed structure layouts; comments explicitly note the STP transport v1 path is effectively obsolete but retained for compatibility.

## `sources/systemtap/stapregex-defines.h`
- Central low-level regex engine constants.
- Defines `NUM_REAL_CHARS` as `129`, not `128`, reserving value `128` as a synthetic “unknown character” bucket while remaining effectively ASCII-only.
- Defines `rchar` as `unsigned char`.
- Integration role: shapes NFA/DFA table sizing and non-ASCII fallback handling throughout the regex compiler.
- Risk/study note: the “ASCII only” restriction is structural, not merely a policy; higher-byte input is intentionally collapsed into the sentinel bucket.

## `sources/systemtap/stapregex-dfa.cxx`
- Implements tagged NFA-to-DFA compilation plus code emission for the SystemTap regex engine.
- `stapregex_compile()` wraps input regexes with padding/fail rules, compiles to `ins` NFA, optimizes it, and constructs a `dfa` with match/fail snippets.
- Core algorithm pieces are `te_closure()` for tagged epsilon-closure with transition priorities, `find_equivalent()` for state reuse via tag-map reordering, and `compute_action()` / `compute_finalizer()` for emitted tag updates.
- `arc_priority` machinery encodes ordered nondeterministic preferences from `FORK` instructions; overflow is detected and reported as `regex_error`.
- Emission methods generate C code over `YYCURSOR`/`YYTAG`/`YYFINAL` macros, with special handling for accept states, NUL termination, longest-match tagged semantics, and unknown-character default spans.
- Integration role: this is the engine that turns parsed regex AST/NFA structures into executable matcher code used later by `stapregex.cxx`.
- Risks/study notes: code is assert-heavy and assumes invariant preservation; comments note known limits around deep branching and an extra fail-state artifact; ownership of temporary regex scaffolding is delicate and manual.

## `sources/systemtap/stapregex-dfa.h`
- Declares the tagged DFA data structures and public compilation/emission APIs.
- Important types: `map_item` for tag-state coordinates, `tdfa_insn`/`tdfa_action` for transition side effects, `arc_priority`, `kernel_point`, `span`, `state`, and `dfa`.
- `dfa` stores the original NFA, linked-list state set, tag bookkeeping (`nmapitems`, `ntags`), initializer/finalizer actions, and outcome snippets.
- Public API is small: constructor/destructor, `emit`, `emit_action`, `emit_tagsave`, pretty-printers, and `stapregex_compile`.
- Integration role: this header is the contract between regex parsing/tree compilation and C-code emission.
- Study note: the linked-list state representation and explicit action lists explain why the implementation can cheaply append states but pays more in equivalence searches.

## `sources/systemtap/stapregex-parse.cxx`
- Recursive-descent parser from regex source text into the internal AST (`regexp` subclasses).
- `cursor` provides escaped-character aware traversal while preserving original positions for diagnostics; it reimplements C-like escapes because SystemTap string literals keep backslashes intact.
- `regex_parser::parse()` optionally inserts tag ops for subexpression capture, starting with group 0 around the whole expression when tagged mode is enabled.
- Parsing supports alternation, concatenation, closures (`* + ? {m,n}`), grouping including non-capturing `(?:...)`, anchors `^`/`$`, character classes, named POSIX-like classes, and escape sequences.
- Safety bounds: repetition counts are capped by `MAX_DFA_REPETITIONS` (`12345`), and many malformed constructs produce `regex_error` with source positions.
- Integration role: front-end for the regex compiler used by `stapregex.cxx`.
- Risks/study notes: uses GNU `case '4' ... '7'` syntax; some recovery is intentionally minimal; character-class inversion excludes `'\0'`, matching later engine assumptions.

## `sources/systemtap/stapregex-parse.h`
- Declares parser-facing types: `cursor`, `regex_parser`, `print_escaped`, and character-class helpers.
- `cursor` abstracts raw/escaped character iteration and position tracking; `regex_parser` encapsulates parse state plus tag-generation bookkeeping.
- Public entrypoint is `regexp *parse(bool do_tag = true)`.
- Integration role: consumed by both AST construction (`stapregex-tree.cxx`) and top-level DFA generation (`stapregex.cxx`).
- Study note: the header makes the parser’s two main modes explicit: normal parsing and tagged parsing for submatch extraction.

## `sources/systemtap/stapregex-tree.cxx`
- Implements regex AST node behaviors, range algebra, NFA instruction emission, and some construction-time optimizations.
- `range` supports segment-based character sets, `range_union`, and `range_invert`; `range_invert` deliberately excludes `'\0'` from the normal inverted domain start.
- `ins_optimize()` collapses chained `GOTO`s and simplifies some `FORK` patterns in the NFA.
- Each AST node (`null_op`, `anchor_op`, `tag_op`, `match_op`, `alt_op`, `cat_op`, `close_op`, `closev_op`, `rule_op`) computes instruction size and emits into contiguous `ins` storage.
- Helper constructors like `str_to_re`, `make_alt`, and `make_dot` perform small structural optimizations, especially for merging character-class alternatives.
- Integration role: middle layer between parsing and DFA conversion.
- Risks/study notes: ownership is manual and asymmetric; `regexp` destructors do not recursively free children, so callers must understand retention/lifetime conventions.

## `sources/systemtap/stapregex-tree.h`
- Declares the regex AST, character-range model, NFA instruction format, and related helpers.
- `ins` is the key binary representation: a compact union encoding opcodes `CHAR`, `GOTO`, `FORK`, `ACCEPT`, `TAG`, `INIT`, with inline CHAR tables.
- `regexp` is the polymorphic base class with size calculation, compilation, anchoring hint, and pretty-print support; subclasses model all regex operators.
- Tag numbering is standardized via `TAG_START(n)` / `TAG_END(n)`.
- Integration role: foundational internal ABI for the entire regex compiler stack.
- Study note: comments explain the priority semantics of `FORK`, which matter later in tagged DFA construction.

## `sources/systemtap/stapregex.cxx`
- Top-level adapter from regex strings to reusable compiled `stapdfa` objects tied to a `systemtap_session`.
- `regex_to_stapdfa()` memoizes DFAs in `s->dfas`, assigns unique function names, and updates session-wide maxima for tag/map storage sizing.
- `stapdfa` constructor parses the regex and compiles it to a DFA with snippets `goto match_success;` / `goto match_fail;`, translating `regex_error` into `SEMANTIC_ERROR`.
- `emit_declaration()` generates a C matcher function operating on `struct context`, using `c->last_match` storage for matched string, result flag, and tag data.
- `emit_matchop_start/end()` provide convenient wrappers for embedding generated calls into larger translated expressions.
- Integration role: this is the boundary from compiler internals to emitted SystemTap runtime code.
- Risks/study notes: generated code assumes specific context fields/macros exist; `strlcpy` truncation behavior is inherited; regex compilation failures are surfaced as semantic compile errors, not runtime issues.

## `sources/systemtap/stapregex.h`
- Public wrapper interface for compiled SystemTap DFAs.
- `stapdfa` stores function name, original input, source token, AST/DFA internals, and tag-mode flag; exposes counts for states/map items/tags and code-emission helpers.
- Declares `regex_to_stapdfa()` as the session-level cache/lookup API.
- Integration role: lightweight façade shielding most callers from `stapregex::*` implementation types.
- Study note: most of the useful behavior is in emission and metrics; ownership of AST/DFA internals is entirely inside `stapdfa`.

## `sources/systemtap/staprun/Makefile.am`
- Automake source for SystemTap runtime tools, distinct from the Dyninst-specific `stapdyn` build.
- Builds installed binaries `staprun`, `stap-merge`, `stapsh`, and pkglibexec helper `stapio`; also creates `libstrfloctime.a` with a per-object warning suppression.
- Common flags embed installation paths and include generated/kernel-facing headers; PIE flags are added globally, with optional `-Werror`.
- `staprun` links mixed C/C++ sources plus `../privilege.cxx` and `../staputil.cxx`, optionally adding NSS-based module verification support.
- `stapio` can optionally link monitor UI dependencies (`jsonc`, `panel`, `ncurses`).
- Integration role: this is the hand-maintained build source for runtime launcher/IO tools and the place where install-time privilege bits are set on `staprun`.
- Risks/study notes: `install-exec-hook` mutates ownership and mode to setgid/setuid-style semantics (`04110`) only when run as root and `stapusr` exists or can be created; that behavior is security-sensitive and build/install-environment dependent.
