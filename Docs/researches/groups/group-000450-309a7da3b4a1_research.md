## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea.sh`
- Purpose: shell oracle for the `mov`-to-`lea` x86-64 relaxation tests; it exits on first mismatch via `set -e`.
- Important symbols/configuration: 32 `grep -q` checks over `x86_64_mov_to_lea{1..16}.stdout`, expecting `lea ...(%rip)` for cases 1-6, 9-10, 13-14 and `mov ...(%rip)` for 7-8, 11-12, 15-16; it checks both `%rax`/`%r26` and `%eax`/`%r26d`.
- Dependencies: POSIX `sh`, `grep`, and pre-generated disassembly/stdout files from the testsuite.
- Integration role: validates linker output formatting/semantics after assembly+link+disassembly, specifically whether GOTPCREL references were relaxed or preserved.
- Risks: tightly coupled to disassembler text formatting, lowercase hex, spacing width, and sign conventions (`lea` regex expects negative displacements, `mov` expects positive-looking offsets).
- Study notes: this file is the quickest map of intended behavior across the numbered `.s` inputs.

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea1.s`
- Purpose: minimal test input for relaxing `movq foo@GOTPCREL(%rip), reg` into `lea`.
- Important symbols/configuration: defines global function `foo`, global entry `_start`, and emits two loads into `%rax` and `%r26`.
- Dependencies: x86-64 ELF assembler syntax with `@GOTPCREL` relocation support.
- Integration role: feeds the corresponding stdout check in `x86_64_mov_to_lea.sh`; visible structure suggests “defined function symbol, externally visible”.
- Risks: relies on architecture/toolchain accepting `%r26`, which makes this test sensitive to assembler/disassembler register naming support.
- Study notes: compare this with cases 3 and 4 to isolate the effect of symbol binding/visibility.

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea2.s`
- Purpose: tests GOTPCREL access against `_DYNAMIC` instead of a normal function symbol.
- Important symbols/configuration: only `_start` is defined; it loads `_DYNAMIC@GOTPCREL(%rip)` into `%rax` and `%r26`.
- Dependencies: linker-provided `_DYNAMIC` symbol and x86-64 GOTPCREL relocation handling.
- Integration role: checks whether gold relaxes references to a dynamic-linker-related symbol the same way as ordinary localizable targets.
- Risks: behavior is inherently tied to linker symbol treatment rather than plain assembly semantics.
- Study notes: useful as a “special symbol” case beside ordinary `foo` cases.

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea3.s`
- Purpose: variant of case 1 where `foo` is not declared `.globl`.
- Important symbols/configuration: local `foo` function, global `_start`, same pair of `movq foo@GOTPCREL(%rip), ...` instructions.
- Dependencies: same assembler/linker GOTPCREL machinery as case 1.
- Integration role: isolates how symbol binding affects relaxation eligibility.
- Risks: none beyond the usual text-output coupling in the harness.
- Study notes: direct local-vs-global comparison against `x86_64_mov_to_lea1.s`.

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea4.s`
- Purpose: variant of case 1 with `foo` explicitly hidden.
- Important symbols/configuration: `.globl foo`, `.hidden foo`, local body, `_start` with two `movq foo@GOTPCREL` loads.
- Dependencies: ELF symbol visibility handling in assembler and linker.
- Integration role: exercises a common relaxation-enabling condition: non-preemptible hidden symbol references.
- Risks: test value depends on gold’s interpretation of visibility during relaxation.
- Study notes: compare with cases 1 and 3 to separate “global but hidden” from “global default” and “local”.

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea5.s`
- Purpose: 32-bit subword variant of the mov-to-lea test using an addend.
- Important symbols/configuration: hidden global `foo`; `_start` uses `movl foo@GOTPCREL+4(%rip), %eax` and `%r26d`.
- Dependencies: x86-64 assembler support for `@GOTPCREL+4` and 32-bit destination registers.
- Integration role: probes whether relaxation is still valid when only the low 32 bits are referenced and the relocation has a `+4` addend.
- Risks: narrower register width may intentionally block some relaxations in other numbered cases; the harness distinguishes 32-bit outputs separately.
- Study notes: this is the first visible case where operand width and addend matter, not just symbol visibility.

## `sources/binutils-gdb/gold/testsuite/x86_64_overflow_pc32.s`
- Purpose: assembly input for provoking relocation-overflow diagnostics.
- Important symbols/configuration: `.data` defines hidden global `foo` and local label `local`; function `bar` emits `lea foo(%rip), %rax` and `lea local(%rip), %rax`.
- Dependencies: x86-64 PC-relative relocation generation for `lea`.
- Integration role: supplies relocations that the harness expects gold to reject with an overflow error under the test’s link layout.
- Risks: the actual overflowing distance is not visible here; the test depends on external linker script/setup.
- Study notes: the mixed global/local references imply the test is about overflow handling, not symbol visibility.

## `sources/binutils-gdb/gold/testsuite/x86_64_overflow_pc32.sh`
- Purpose: checks that the overflow test emitted the expected linker diagnostic.
- Important symbols/configuration: `check()` helper wraps `grep -q`; expected pattern is `function bar:(.*): error: relocation overflow` in `x86_64_overflow_pc32.err`.
- Dependencies: POSIX `sh`, `grep`, `cat`, and stderr capture from the test driver.
- Integration role: validates error reporting rather than linked output bytes.
- Risks: regex depends on diagnostic wording and inclusion of `function bar`; comments note that exact variable ordering in `.data` is intentionally not asserted.
- Study notes: this is a diagnostic-stability test, not a semantic output test.

## `sources/binutils-gdb/gold/tilegx.cc`
- Purpose: full TILE-Gx target backend for gold: target registration, relocation scanning/application, GOT/PLT construction, TLS optimization, IFUNC/IRELATIVE handling, and incremental-link support.
- Important symbols/configuration: constants `TILEGX_GOT_RESERVE_COUNT`, `TILEGX_GOTPLT_RESERVE_COUNT`, `TILEGX_INST_BUNDLE_SIZE`; major classes `Output_data_plt_tilegx`, `Target_tilegx`, `Tilegx_relocate_functions`, `Target_selector_tilegx`; per-ABI `tilegx_info` specializations for 32/64-bit and LE/BE; `plt_entry_size = 40`.
- Dependencies: core gold subsystems (`Layout`, `Symbol_table`, `Output_data_got`, `Output_data_reloc`, `Copy_relocs`, `tls`, GC/ICF helpers), ELF constants/types from `elfcpp`, and target-specific enums from `tilegx.h`.
- Integration role: this is the linker’s TILE-Gx policy layer. `scan_relocs` decides what sections/relocs/PLT/GOT state must exist; `Relocate::relocate` applies static relocations; target selectors instantiate the backend for matching ELF machine/endianness/class.
- Notable implementation points: hand-coded PLT stubs and first-entry bytes; `.got`, `.got.plt`, `.rela.dyn`, and `.rela.plt` ordering rules; IFUNC uses `R_TILEGX_IRELATIVE` where possible; TLS has an explicit relaxation state machine (`TLSOPT_NONE/TO_IE/TO_LE`) and opcode rewriting in `tls_relax`; relocation behavior is table-driven through large `howto[]` arrays.
- Risks: several visible `FIXME`/unsupported paths (`TLS_DESC`, incremental IRELATIVE note, `__tls_get_addr` hack); correctness depends on delicate instruction-bit patching and section-order invariants; many branches distinguish PIC/shared/static/final-value-known, which is easy to regress.
- Study notes: start with `Target_tilegx::Scan::{local,global}`, then `optimize_tls_reloc`, then `Relocate::relocate`; PLT/GOT layout is encoded in `got_section`, `make_plt_section`, `fill_plt_entry`, and `do_write`.

## `sources/binutils-gdb/gold/timer.cc`
- Purpose: implements `gold::Timer`, a small wall/user/sys time accounting helper.
- Important symbols/configuration: `Timer::start`, `stamp`, `get_elapsed_time`, `get_pass_time`; static `ticks_per_sec` initialized once by `Timer_init`; fallback to `get_run_time()` when `times()` is unavailable.
- Dependencies: `unistd.h`, optional `sys/times.h`, `libiberty.h`, and `timer.h`.
- Integration role: supports profiling/debug timing of linker passes; `workqueue.cc` uses it for per-task debug logging.
- Risks: pass timestamps are only meaningful if `start()`/`stamp()` are called in order; millisecond conversion depends on platform tick frequency; fallback mode loses user/sys split.
- Study notes: `stamp(n)` records absolute times, while `get_pass_time(n)` returns deltas against the previous stamp/start.

## `sources/binutils-gdb/gold/timer.h`
- Purpose: declares the `Timer` API and `TimeStats` data structure.
- Important symbols/configuration: `TimeStats { long user, sys, wall; }`, three-pass storage `pass_times_[3]`, noncopyable private copy operations.
- Dependencies: none beyond surrounding gold headers at include sites.
- Integration role: lightweight public utility header for code that wants elapsed/pass timing.
- Risks: fixed pass count of 3 is hard-coded in assertions and storage.
- Study notes: API is intentionally minimal; all values are documented as milliseconds.

## `sources/binutils-gdb/gold/tls.h`
- Purpose: shared TLS relocation utilities used by target backends.
- Important symbols/configuration: `tls::Tls_optimization` enum (`NONE`, `TO_LD`, `TO_LE`, `TO_IE`); inline helpers `check_range` and `check_tls`.
- Dependencies: `elfcpp.h` and `reloc.h` for ELF types and relocation context.
- Integration role: provides common vocabulary and validation hooks for per-target TLS relaxation/relocation code; `tilegx.cc` uses the enum heavily.
- Risks: `check_range` uses `offset > view_size`, so callers must understand whether equality is valid for their relocation width; helpers report errors rather than aborting.
- Study notes: this header is policy-light; targets still decide which optimizations are legal.

## `sources/binutils-gdb/gold/token.h`
- Purpose: defines the workqueue’s token-based synchronization primitives and RAII helpers.
- Important symbols/configuration: `Task_list`, `Task_token` (either write-lock or blocker), RAII wrappers `Task_write_token`, `Task_block_token`, generic `Task_lock_obj`, and fixed-capacity `Task_locker` with `max_task_count = 4`.
- Dependencies: forward-declared `Task`/`Condvar`; methods rely on `Task` list linkage and `gold_assert`.
- Integration role: this is the lock/blocking model used by `Workqueue`; tasks advertise required tokens, and the queue schedules around them.
- Risks: correctness relies on external discipline that all token manipulation happens under the workqueue lock; `Task_locker` silently assumes at most four tokens per task; misuse is mostly assertion-detected.
- Study notes: blocker tokens count prerequisites; write tokens serialize exclusive access; waiting tasks are stored directly on the token.

## `sources/binutils-gdb/gold/version.cc`
- Purpose: prints gold’s version banner and exposes the version string.
- Important symbols/configuration: `static const char* version_string = "1.16"`, `print_version(bool print_short)`, `get_version_string()`.
- Dependencies: `../bfd/bfdver.h` for `BFD_VERSION_STRING`, C stdio, and `std::string`.
- Integration role: CLI/reporting support, formatting output as `GNU gold (<bfd version>) <gold version>`.
- Risks: `version_string` is manually maintained despite the comment saying it should eventually come from `configure.ac`; easy place for stale releases.
- Study notes: it strips surrounding parentheses from `BFD_VERSION_STRING` before printing.

## `sources/binutils-gdb/gold/workqueue-internal.h`
- Purpose: internal abstraction layer between generic workqueue logic and thread-management implementations.
- Important symbols/configuration: abstract `Workqueue_threader` with `set_thread_count` and `should_cancel_thread`; threaded implementation `Workqueue_threader_threadpool` with `check_thread_count_`, `desired_thread_count_`, and `threads_`.
- Dependencies: `gold-threads.h`, `workqueue.h`, `<csignal>`.
- Integration role: lets `Workqueue` stay agnostic between single-threaded and threadpool execution.
- Risks: `check_thread_count_` is a coarse cancellation flag; thread-count bookkeeping is split across this class and `workqueue-threads.cc`.
- Study notes: `process(int)` simply forwards to `Workqueue::process`, so scheduling remains centralized in `Workqueue`.

## `sources/binutils-gdb/gold/workqueue-threads.cc`
- Purpose: pthread-backed implementation of the threaded workqueue runtime, compiled only with `ENABLE_THREADS`.
- Important symbols/configuration: `Workqueue_thread` wraps detached `pthread_create`; `Workqueue_threader_threadpool::{set_thread_count, should_cancel_thread, process}` manage dynamic thread creation/cancellation.
- Dependencies: `pthread`, `gold-threads.h`, `workqueue.h`, `workqueue-internal.h`, and debug/error helpers from `gold.h`.
- Integration role: supplies the concrete threadpool used when `General_options::threads()` is enabled.
- Risks: detached threads self-delete, so shutdown/debugging is less deterministic; `threads_` is incremented in the create loop outside the threadpool lock, which is worth auditing under concurrent `set_thread_count` calls.
- Study notes: cancellation is cooperative; worker threads periodically ask `should_cancel_thread(thread_number)` through `Workqueue`.

## `sources/binutils-gdb/gold/workqueue.cc`
- Purpose: core task scheduler for gold, handling ready queues, waiting-on-token queues, lock release, wakeups, and optional task timing/debug logging.
- Important symbols/configuration: `Task_list` method implementations; `Workqueue_threader_single`; `Workqueue::{queue, queue_soon, queue_next, process, find_and_run_task, release_locks, return_or_queue}`; counters `running_` and `waiting_`.
- Dependencies: `options.h`, `timer.h`, `workqueue.h`, `workqueue-internal.h`, and thread primitives from `gold-threads.h`.
- Integration role: this is the execution engine for almost all post-option linker work. Tasks declare dependencies via `Task_token`s, and the workqueue decides when/how they run.
- Notable behavior: maintains two runnable queues (`first_tasks_` for priority/soon work, `tasks_` for normal work); when a task finishes, `release_locks` may immediately hand back a newly runnable task to the same worker to reduce latency; debug builds time each task.
- Risks: concurrency correctness is subtle and distributed across queue state, token waiting lists, and threader callbacks; starvation/fairness is intentionally biased toward `queue_soon`/`queue_next`.
- Study notes: the control-flow center is `find_and_run_task`; pairing it with `release_locks` explains nearly all scheduling decisions.

## `sources/binutils-gdb/gold/workqueue.h`
- Purpose: public workqueue/task API used by the linker’s task graph.
- Important symbols/configuration: abstract `Task` interface (`is_runnable`, `locks`, `run`, `get_name`), convenience wrappers `Task_function_runner` and `Task_function`, and the `Workqueue` API (`queue`, `queue_soon`, `queue_next`, `process`, `set_thread_count`, `add_blocker`).
- Dependencies: `gold-threads.h`, `token.h`, and `std::string`.
- Integration role: defines how linker subsystems express units of work and dependency ordering without embedding thread logic directly.
- Risks: task lifetime is owned by the queue and `Task_function` owns both `runner_` and `blocker_`, so caller ownership must be clear; naming/debugging is lazy and non-essential.
- Study notes: `Task_function` is the simplest example of the model: wait on one blocker, then call a runner object, then self-clean on deletion.
