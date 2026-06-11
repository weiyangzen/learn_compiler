# Research: sources/binutils-gdb/gprofng/testsuite/lib/smalltest.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/mttest.c`
Synthetic multithreading benchmark for gprofng display tests: `main` allocates aligned `workStruct_t` storage, calibrates `loop_count` via `compute_set`, and runs `locktest()` across `scripttab` scenarios such as `lock_global`, `trylock_global`, `lock_local`, `cond_*`, and `sema_global`, recording wall/CPU/sync timings in `Workblk` fields and emitting `mttest.acct`. It depends on external `gethrtime/gethrvtime`, pthreads/semaphores, and optional Linux `clone`/futex paths; study the conditional `CLONE`/`BOUND` models, queueing via `fetch_work`, and output aggregation in `dump_arrays`, and note nonportable/fragile areas such as manual clone stacks, `element` pointer bumping/leak, `cond_timeout_global` using two mutexes for one flag, and timing/assert assumptions tied to process/LWP identity.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/Makefile`
Build script for the `synprog` test executable plus DSOs `so_syn.so` and `so_syx.so`; `SRCS` pulls in `../mttest/gethrtime.c`, links `synprog` with `-Wl,-E -ldl -lrt`, and includes shared test harness rules from `../../lib/Makefile.skel`. Integration-wise it ensures the executable exports symbols needed by dlopened objects and that the experiment target runs `$(COLLECT)` over `./synprog`; risks are hidden dependencies on unseen `Makefile.skel`, runtime reliance on local `./so_*.so` paths, and platform sensitivity of `$(SHAREDOPT)`/`-lrt`.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callso.c`
Implements the `callso` workload by `dlopen`ing `./so_syn.so`, resolving `so_cputime`, repeatedly invoking it until `testtime` expires, then logging timing with `wlog`/`whrvlog`; the static `so_object` makes DSO lifetime explicit through `closeso()`. It depends on `dlfcn.h`, `errno`, and `stopwatch.h` globals (`testtime`, `gethrtime`, `gethrvtime`); study it with `so_syn.c`, and note single-threaded/global-state assumptions, old-style `int (*)()` typing, and that both caller and callee are independently time-bounded so one invocation may already consume the whole window.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callsx.c`
Near-clone of `callso.c` for `./so_syx.so` and symbol `sx_cputime`, used to generate a second dynamic-loading profile shape; it logs start/end, loops until `testtime`, and routes teardown through `closesx()`. The important difference is that `closesx()` has `dlclose` compiled out with `#if 0`, so the handle is intentionally retained; risks include persistent DSO state/leaks across invocations, typoed error text (`callso`), and the same singleton/non-thread-safe behavior as `callso.c`.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/check_results.pl`
Minimal post-processing wrapper that loads `acct.pm`, treats acct columns `1` and `2` as time fields, reads an acct file plus an `er_print` output file, creates a diff, and exits through `acct::set_retVal(0)`. Its integration role is test verdict generation for `synprog`; dependencies are Perl, `acct.pm`, and the caller providing two filenames, and the main study note is that validation policy lives almost entirely in `acct.pm`, not here.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/endcases.c`
Purpose-built source-mapping stressor for profilers/debuggers: `endcases()` repeatedly exercises locally inlined code, header-defined inline code, macros, and function bodies assembled through `#include` fragments (`inc_*` headers), then logs timing. Important symbols are `burncpu`, `xinline_code`, `s_inline_code`, `ext_inline_code`, and the include-spliced functions `inc_brace/inc_body/inc_entry/inc_middle/inc_exit`; dependencies are `stopwatch.h` plus the header fragments, and the main risk/study point is that syntax is intentionally unnatural and fragile because line attribution corner cases are the test.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/fitos.c`
CPU-bound numeric workload using a simple K&R-style LCG (`IA/IC/IM`, `my_irand`) to accumulate pseudo-random values and threshold counts inside a `testtime` loop, then logging via `whrvlog`. It depends only on `stopwatch.h`; integration-wise it provides deterministic user-time work with integer/float conversion behavior, and the main caveats are global RNG state (`current_random`) and minor statistical bias from float-based range scaling.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_body.h`
Header fragment containing only a loop body block that burns CPU with `volatile float x` and `jmax = n * 2000000`; it exists to be textually inserted into other functions for attribution tests. It depends on an in-scope `n` and valid statement context, so the study note is that it is not a standalone API header but a deliberate preprocessor splice unit.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_brace.h`
Another include fragment that expands to a brace-delimited loop block identical in behavior to `inc_body.h`, used by `endcases.c` to test a function whose body arrives via header inclusion. Dependencies and risks are the same: it assumes surrounding function syntax and an in-scope `n`, so moving/reusing it casually will break parsing.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_entry.h`
Header fragment representing the opening of a function body and immediately including `inc_body.h`; `endcases.c` uses it to test second-level include attribution at function entry. It depends on being placed directly after a function declarator, and its unmatched opening brace is intentional and syntax-fragile.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_exit.h`
Companion fragment for exit-side include testing: it includes `inc_body.h` and then closes the function with `}`. Its only integration role is source-line edge-case generation, and the main risk is structural: it must appear in exactly the right syntactic position to balance surrounding code.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_func.h`
Header containing a full external function definition `inc_func(int n)` that burns CPU in a loop. It is included directly into `endcases.c` to make the function’s physical source location a header rather than a `.c` file; the main study note is that it would create multiple external definitions if included in more than one translation unit.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_inline.h`
Defines `ext_inline_code(int)` and optionally annotates it with `always_inline` unless `NO_INLINE` is set, so `endcases.c` can compare local inline bodies with header-provided inline bodies. Despite the naming, it is not `static inline`; that matters because cross-TU inclusion would violate normal one-definition expectations.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_macro.h`
Defines macro `extburncpu(n)` that mutates caller-scope variables `x` and `j` to burn CPU. Its role is to inject externally defined macro work into `endcases.c`; study notes are classic macro hazards: no `do { } while (0)`, weak parenthesization, and hard dependence on caller-local identifiers.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/iosyn.c`
Collection of IO-tracing workloads: `ioerror()` intentionally issues bad stdio/syscall patterns, `iofile()` and `iotest()` perform traced buffered/raw IO and write aggregate counters to global `fid2`, and `memorymap()` creates, mmaps, mutates, copies, remaps, and deletes pseudo-database files. Dependencies include `stopwatch.h`, libc/syscall IO APIs, global `fid2`, and large globals like `buffer[SIZE]`; integration-wise this feeds gprofng’s IO accounting, and risks are intentionally dangerous behavior (NULL/invalid paths, format-string misuse, leaked buffers, `MAP_FIXED` at `0x80000000`, platform-specific mmap assumptions).

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/pagethrash.c`
Memory locality/page-fault workload that allocates `thrashmb` megabytes, page-aligns the usable region manually, touches every page while timing each touch with a `stopwatch_t`, then frees and logs totals. It depends on `stopwatch.h` and `getpagesize`; its integration role is page-thrash timing for the test suite, and the key study note is that stopwatch overhead is part of what is being measured, not just fault cost.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syn.c`
Shared object exporting `so_cputime()` and constructor `so_init()`, with internal worker `so_burncpu()` that loops for `testtime` and logs CPU/wall time. It depends on `stopwatch.h` provided by the main program’s link/export setup; integration-wise it is the DSO target for `callso`, and notable test quirks are the intentional `malloc(13)` leak and constructor side effect on load.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syx.c`
Second shared object variant mirroring `so_syn.c` but exporting `sx_cputime()`/`sx_init()` and `sx_burncpu()`. Its role is to give the harness a separate DSO name/symbol pair for alternate load/unload behavior; risks and study notes match `so_syn.c`, especially the intentional leak and constructor logging.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/stopwatch.c`
Common timing/logging implementation: stopwatch allocation/start/stop/print, wall/CPU delta formatting, relative timestamp logging (`wlog`), and human-readable date/time helpers. It depends on external `gethrtime/gethrvtime` plus `init_micro_acct`; integration-wise nearly every `synprog` workload and DSO uses it, and important risks are uninitialized `w->max` in `stpwtch_alloc`, repeated use of `fprintf(stderr, cvdbuf)`/`fprintf(stderr, buf)` with non-literal format strings, and pervasive static buffers/time-state that make the API non-thread-safe.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/stopwatch.h`
Shared interface declaring `hrtime_t`, `testtime`, logging helpers, and `stopwatch_t` fields used across `synprog`, helper workloads, and DSOs. It depends on external `gethrtime/gethrvtime` implementations and acts as the local ABI contract; study notes are that prototypes are old-style (`extern hrtime_t gethrtime ();`) and the globally shared `testtime` couples all workloads to one timing policy.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/synprog.c`
Main synthetic driver for gprofng display tests: it parses a dot-separated script through `commandline()`, dispatches workload verbs from `scripttab`, writes acct and IO-trace files, and can fork, clone, exec, popen, system, and signal itself to generate varied runtime patterns. Key pieces are `DEFAULT_COMMAND`, the per-verb `acctname/param/noverify` metadata, child accounting name propagation via `_SP_NAME`, and many workload functions (`cputime`, `recurse`, `sigprof`, `tailcallopt`, etc.); dependencies include `stopwatch.h`, external clock helpers, and helper TUs, while risks/study notes include intentional crash/error paths, obsolete `sigset`, global mutable child-state, `clone` stack management, format-string issues, and apparent real defects such as `do_forkexec/do_vforkexec` calling `execl` with uninitialized `arg0/arg1`.

## `sources/binutils-gdb/gprofng/testsuite/lib/acct.pm`
Core comparison engine for the testsuite: it parses `.acct` files into `%Acct`, parses `er_print` output into `$Erp`, applies configurable diff rules and thresholds (`%RANGE`, `%Rules`, `@Comparison`), emits `diff.out`/`discrepancy.out`/helper scripts, and returns canonical error codes. It integrates directly with `check_results.pl` and optional side files like `rules.txt` and `caller_callee.out`; study notes are heavy global state, side-effectful file IO, string-format rounding before comparisons, and complex control flow in `doComp`/`checkUnknown` that effectively defines pass/fail semantics for these performance tests.

## `sources/binutils-gdb/testsuite/lib/smalltest.c`
Tiny standalone benchmark that defines `gethrtime()` via `clock_gettime`, then spins for roughly two seconds incrementing a volatile long and printing the final count/value. It has no relation to the richer `stopwatch` stack beyond timing style; the main risk is a format mismatch printing `x` with `%lld` even though `x` is `long`.

## `sources/binutils-gdb/include/MAINTAINERS`
Documentation pointer file redirecting readers to `../binutils/MAINTAINERS`. Its role is repository organization only; there is no code/config behavior here.

## `sources/binutils-gdb/include/alloca-conf.h`
Portability shim selecting the right `alloca` implementation or declaration based on Autoconf macros, compiler, and platform (`HAVE_ALLOCA_H`, `C_ALLOCA`, GCC builtins, AIX pragma, MSVC `_alloca`). It depends on `config.h` and is meant to normalize stack allocation across the tree; the study note is that correctness here is entirely macro-configuration driven, so bad feature tests can silently change semantics.

## `sources/binutils-gdb/include/ansidecl.h`
Large compiler-compatibility header defining `GCC_VERSION`, `inline` handling, a broad `ATTRIBUTE_*` family, `EXPORTED_CONST`, `ENUM_BITFIELD`, and `DISABLE_COPY_AND_ASSIGN`. It is an integration cornerstone for portable source and ABI annotations across binutils/GDB, and the main risks are macro namespace pollution and behavior changes across C vs. C++ or older compiler versions.

## `sources/binutils-gdb/include/aout/aout64.h`
Central a.out object-format definition header: it describes on-disk exec headers, symbol tables, standard/extended relocations, magic numbers, and many `N_*` layout/address macros for text/data/reloc/string offsets. It depends on BFD types/macros and target-specific page/layout macros; its role is ABI-critical for legacy a.out backends, and the main study note is that much behavior is macro-overridable and heuristic, especially around ZMAGIC/QMAGIC layout and endianness/word-size coupling.

## `sources/binutils-gdb/include/aout/ar.h`
Defines GNU/BSD-style archive magic strings and `struct ar_hdr`, including thin archive magic and the `ARMAP_TIME_OFFSET` rule for symbol-table members. It is an on-disk ABI header for archive readers/writers; the notable caveat is that consumers must also respect external archive conventions like even-byte member alignment.

## `sources/binutils-gdb/include/aout/host.h`
Very small host-parameter header that provides `SEGMENT_SIZE` defaults for a.out hosts such as `pyr` and `is68k` if not defined elsewhere. Its role is to feed layout macros in other a.out headers; the study note is that it is intentionally incomplete and relies on target code to define missing cases.

## `sources/binutils-gdb/include/aout/hp.h`
HP-UX-specific override of `struct exec` and associated macros for a.out handling, then inclusion of `../a.out.gnu.h` with adjusted `N_MAGIC/N_MACHTYPE/N_BADMAG` behavior and HP machine IDs. It is explicitly marked obsolete, so its integration role is legacy compatibility; the main risk is tight macro coupling and historical assumptions about HP layouts.

## `sources/binutils-gdb/include/aout/hppa.h`
Umbrella include for HPPA object-format headers: `filehdr.h`, `aouthdr.h`, `scnhdr.h`, `spacehdr.h`, and `syms.h`. There is no local logic beyond aggregation; study focus should be on the included headers, which are not visible here.

## `sources/binutils-gdb/include/aout/ranlib.h`
Defines the `__.SYMDEF` archive index layout through `struct symdef` plus BSD-compatible aliases like `ranlib`, `ran_strx`, and `ran_off`. It is an archive-format ABI header; the key study note is that field widths use `unsigned long`, reflecting historical format assumptions.

## `sources/binutils-gdb/include/aout/stab.def`
Macro-driven table of STABS debug-code definitions plus extensive semantic comments for each stab kind and known conflicts/duplicates. Its integration role is data-source generation for enum headers and debugger-related code, and the important study note is that duplicate numeric codes are intentional and documented rather than a mistake.

## `sources/binutils-gdb/include/aout/stab_gnu.h`
GNU wrapper around `stab.def` that turns the macro table into `enum __stab_debug_code` and adds Solaris-specific `N_SO_*` language codes plus `NF_*` floating-point type tags. It depends on the include-time macro protocol used by `stab.def`; its role is typed access to STABS codes, and the main caveat is that the macro-include pattern is easy to misuse if included in the wrong context.

## `sources/binutils-gdb/include/aout/sun4.h`
Sun4/SPARC-specific a.out extension header overriding page/layout macros and defining reverse-engineered dynamic-linking structures such as `external_sun4_dynamic` and `external_sun4_dynamic_link`. It is ABI-relevant for SunOS4-style shared libraries and PLT/GOT/dynamic tables; the main study note is that many definitions are explicitly heuristic or inferred from behavior, so portability and exactness are fragile.
