## `sources/binutils-gdb/gprofng/src/ipc.cc`
- Purpose: top-level IPC server loop and request dispatcher for `gprofng`’s analyzer backend. It reads decoded request names from `IPCrequest`, routes them through a very large string-command switch, and writes typed responses via `ipcio.cc`.
- Important symbols/config: global IPC state (`ipc_flags`, `ipc_trace_level`, `ipc_protocol`, `ipc_single_threaded_mode`, `ipcThreadPool`), cancellation globals (`cancellableChannelID`, `cancelRequestedChannelID`), crash state (`fatalError*`), logging helpers, `check_env_args()`, `print_ipc_protocol_confirmation()`, `ipc_mainLoop()`, `ipc_doWork()`, `table_name()`.
- Dependencies: heavily coupled to `ipcio.h` wire helpers (`readInt`, `writeArray`, `writeResponseGeneric`, `setProgress`), session/view globals (`dbeSession`, `theApplication`, `theDbeApplication`), and a very broad `dbe*` API surface from profiling/session code.
- Integration role: this is the command surface exposed to the GUI/front-end. It maps protocol command strings like `getFiles`, `setCurMetricsV2`, `getTLData`, `QUIT` to backend operations, including progress reporting and cancellation hooks.
- Risks: signal handlers call non-async-signal-safe work (`system`, `mkdir`, `creat`, `snprintf`, `wait`, heap free); `fatalErrorCounter` is unsynchronized; `currentRequestID/currentChannelID` are globals updated per worker and can race in multithreaded mode; ownership is inconsistent (`free`, `delete`, `destroy` vary per returned vector type); the dispatcher is monolithic and stringly typed, making protocol drift and missing cleanup easy.
- Study notes: cancellation is intentionally partial and channel-based; some commands mark `setCancelImmediate()` for fast abort. Several commands still hardcode view `0`, showing old single-view assumptions inside newer `V2` APIs.

## `sources/binutils-gdb/gprofng/src/ipcio.cc`
- Purpose: IPC wire-format implementation for request decoding, response encoding, buffer pooling, handshake/ack/cancel handling, and request submission into the worker thread pool.
- Important symbols/config: low-level type tags `L_*`, globals `currentRequestID`, `currentChannelID`, `responseBufferPool`; `IPCrequest` read path, `IPCresponse` write path, `BufferPool`, `cancelNeeded()`, `readRequestHeader()`, `setProgress()`.
- Dependencies: `vec.h` for typed vectors, `util.h` for allocation/helpers, `DbeThread.h` for `DbeQueue`, `Experiment.h` for broader runtime types, plus globals defined in `ipc.cc`.
- Integration role: bridges stdin/stdout framed messages to in-memory request objects. `readRequestHeader()` performs immediate ACKs, handshake replies, and cancel bookkeeping before queuing normal work to `ipc_doWork`.
- Risks: decoding trusts protocol correctness and aborts on unexpected types; `readByte()`/hex framing is custom and fragile; static temporary globals (`iVal`, `sVal`, etc.) make read helpers non-reentrant; cancellation logic is channel-global rather than request-specific; response serialization is protected by a single global mutex, which avoids wire interleaving but serializes all writers.
- Study notes: arrays are encoded recursively using `Vector` runtime type information. `sendAVal()` depends on `VecType` specialization coverage, so adding new vector element types requires protocol updates here.

## `sources/binutils-gdb/gprofng/src/ipcio.h`
- Purpose: public IPC interface definition shared between the dispatcher and wire-format code.
- Important symbols/config: buffer sizes, request/response status/type constants, protocol/version constants (`IPC_PROTOCOL_STR`, `IPC_VERSION_NUMBER`), `IPCrequestStatus`, `IPCTraceLevel`, and the `IPCrequest`, `IPCresponse`, `BufferPool` classes.
- Dependencies: `pthread.h`, `gp-defs.h`, `StringBuilder.h`; forward-declares `DbeThreadPool`.
- Integration role: defines the ABI contract inside the backend for how requests are buffered, how responses are framed, and what helper functions are available to command handlers.
- Risks: `BUFFER_SIZE_SMALL` and `BUFFER_SIZE_MEDIUM` are both `512`, so the naming does not distinguish capacity; `IPCrequest::rgetc()` is unchecked; `responseThreadPool` is declared `extern` but not shown in this subset.
- Study notes: protocol version is fixed at `38`; handshake support in `ipc.cc`/`ipcio.cc` uses this constant directly.

## `sources/binutils-gdb/gprofng/src/parse.cc`
- Purpose: selected `Experiment` parsing/build-up logic for runtime map records, dynamic functions, hardware counters, Java compiled methods/threads, GC events, samples, and Linux kernel symbol ingestion.
- Important symbols/config: `Experiment::mrec_insert`, `process_*` handlers, `get_dynfunc_lo`, `create_dynfunc`, `func_cmp`, `register_metric`, `process_Linux_kernel_cmd`, plus use of `MapRecord`, `LoadObject`, `Function`, `JMethod`, `JThread`, `GCEvent`, `Sample`.
- Dependencies: core model classes (`DbeSession`, `Experiment`, `Function`, `LoadObject`, `Module`, `Sample`, `Elf`, `PRBTree`, `Emsg`) and utility helpers like `dbe_sprintf`, `GTXT`, `NTXT`.
- Integration role: converts collector/log records into the analyzer’s internal model: load/unload mappings, synthetic functions for gaps, counter metadata, JVM/JIT entities, sample labels, and kernel symbols from `kallmodsyms`.
- Risks: many handlers take ownership of raw `char*` and manually `free` them; sorting `mod->functions` repeatedly may be expensive; kernel symbol parsing is format-sensitive and skips many patterns heuristically; `process_jcm_unload_cmd()` explicitly ignores unload ambiguity due to JVMPI design.
- Study notes: dynamic/static gap filling in `process_fn_load_cmd()` is important for source/disassembly completeness. Hardware-counter registration also mutates `coll_params` and machine model naming, so parsing affects both metrics and UI-visible configuration.

## `sources/binutils-gdb/gprofng/src/source.h`
- Purpose: minimal source-file metadata structure used by profiling/symbol code.
- Important symbols/config: `Source_File` fields `name`, `ncalls`, `num_lines`, `nalloced`, and generic per-line storage `void **line`.
- Dependencies: none beyond C types.
- Integration role: referenced by symbol-table entries (`symtab.h`) to attach file/line context to functions/basic blocks.
- Risks: `line` is untyped and ownership/lifetime are external; linked-list layout (`next`) suggests manual memory management.
- Study notes: this is a compatibility-style C struct rather than a richer C++ model, likely inherited from older gprof code.

## `sources/binutils-gdb/gprofng/src/stab.h`
- Purpose: constants and struct definitions for stabs debug symbols, including analyzer-specific extensions.
- Important symbols/config: `struct stab`, stab record types (`N_FUN`, `N_SO`, `N_SLINE`, etc.), analyzer extensions (`N_CPROF`, `N_BROWS`), code-tag markers, `N_SO_*` language tags, floating-point encoding tags.
- Dependencies: none in this header; intended to supplement `<a.out.h>` semantics for ELF-hosted stab processing.
- Integration role: shared reference for symbol/debug parsers that need to decode stabs metadata and analyzer-specific annotations.
- Risks: dense macro namespace with many magic values; consumers must interpret `n_desc`/`n_other` context-sensitively.
- Study notes: the header is declarative only, but it documents binary/debug-info expectations that affect source mapping and cache-profile annotations.

## `sources/binutils-gdb/gprofng/src/symtab.h`
- Purpose: symbol-table data model for mapping addresses to human-readable profiling information.
- Important symbols/config: `Sym` struct with address bounds, function/source identity, basic-block arrays (`NBBS` fixed at 10), histogram stats, call-graph stats, and caller/callee arc links; `Sym_Table`; APIs `get_symtab`, `sym_lookup`, `symtab_finalize`.
- Dependencies: `source.h` and external `bfd_vma`/`arc` definitions.
- Integration role: this is the canonical per-symbol representation used by classic gprof-style reporting, call graph propagation, and address lookup.
- Risks: `NBBS` is fixed-size and may truncate detailed BB metadata; heavy struct packing with many responsibilities increases mutation complexity; external ownership of `name`/`file` is implicit.
- Study notes: comments clarify the core contract: `addr` and `name` are always valid, while file/line may be absent.

## `sources/binutils-gdb/gprofng/src/util.cc`
- Purpose: large grab-bag of utility implementations: time arithmetic, typed value formatting/comparison, string/path parsing, CRC/checksum helpers, filesystem/process helpers, XML unescaping, recursive vector destruction, and worker-thread-backed `stat`.
- Important symbols/config: `TValue` conversion/formatting methods; parsing helpers (`read_line`, `split_str`, `parse_qstring`, `parse_fname`); path helpers (`canonical_path`, `get_relative_link`); filesystem helpers (`dbe_stat`, `dbe_read_dir`, `dbe_create_directories`, `dbe_delete_file`); CRC functions; `destroy(void*)`.
- Dependencies: `util.h`, `StringBuilder`, `StringMap`, `Application`, `vec.h`, pthreads, POSIX FS/process APIs.
- Integration role: shared substrate across analyzer code and IPC commands, especially for file browsing, string decoding, path normalization, and vector cleanup of IPC-returned compound structures.
- Risks: several helpers shell out with unsanitized path strings (`mkdir -p`, `rm`, `rmdir`), explicitly noting path-with-spaces limitations; worker-thread cancellation around `stat64` leaks complexity and can intentionally abandon thread-owned memory until worker exit; `get_relative_link()` variable naming is counterintuitive (`path_to`, `path_from` usage merits recheck when modifying).
- Study notes: `destroy(void*)` is central to IPC memory hygiene; it relies entirely on `Vector::type()` runtime tags. `dbe_stat_internal()` caches directory existence and may shortcut later failures/successes based on prior observations.

## `sources/binutils-gdb/gprofng/src/util.h`
- Purpose: public utility declarations, inline helpers, portability shims, and common macros.
- Important symbols/config: inline `max/min/streq`, basename/string helpers, time conversions, `dbe_stat_t` musl/non-musl typedefs, exported utility prototypes, `SWAP_ENDIAN`, `ARR_SIZE`.
- Dependencies: `libiberty.h`, `gp-defs.h`, `gp-time.h`, `i18n.h`, `debug.h`, system headers.
- Integration role: common include for both C and C++ parts of the codebase, exposing formatting, path, FS, checksum, and timing helpers with C linkage where needed.
- Risks: inline names like `max`/`min` are generic and can collide; C/C++ boundary is mixed carefully but still broad.
- Study notes: `catch_out_of_memory()` is only declared here in C++ mode; its implementation is outside the provided subset.

## `sources/binutils-gdb/gprofng/src/vec.h`
- Purpose: homegrown templated dynamic vector with runtime type tagging used pervasively across gprofng and its IPC layer.
- Important symbols/config: `Vector<T>` methods (`append`, `insert`, `remove`, `sort`, `bisearch`, `destroy`), `VecType` enum, specialized `type()` declarations, `Destroy`/`VecSize`/`Vec_loop` macros, custom templated `qsort`.
- Dependencies: `libiberty.h`, C runtime allocation/string APIs.
- Integration role: foundational container for nearly every IPC payload and many core model collections. Its `type()` specializations are what let `ipcio.cc` serialize nested vectors generically.
- Risks: bounds are largely asserted rather than hardened; `remove()` leaves the removed item copied into the vacated tail slot, which is only “good when ITEM is a pointer type”; ownership semantics differ between generic `destroy()` and `Vector<char*>::destroy()`; manual memory management and raw `memmove`/`xrealloc` dominate.
- Study notes: if a new `Vector<...>` element type is introduced and ever crosses IPC boundaries, both `type()` specialization and `sendAVal()/readAVal()` support must be added.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Intface.java`
- Purpose: tiny Java interface used by the synthetic Java workload.
- Important symbols/config: declares `add_int(int)` and `add_double(int)`.
- Dependencies: implemented by `Routine`.
- Integration role: likely ensures interface dispatch paths appear in profiles, not just direct concrete-class calls.
- Risks: none in isolation.
- Study notes: useful for testing Java method attribution across interface calls.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Launcher.java`
- Purpose: synthetic dynamic-class loader for exercising profiling of runtime-defined Java bytecode.
- Important symbols/config: embedded classfile bytes `bClassGenerated`, singleton `DynClassLoader`, reflective invocation of dynamically defined class `main`.
- Dependencies: Java reflection, custom inner `ClassLoader`.
- Integration role: drives a dynamic-loading scenario so gprofng can observe/generated methods not present as `.class` files on disk.
- Risks: raw embedded bytecode must stay consistent with the expected class name/signatures; exception handling only reports coarse failure categories.
- Study notes: only invokes the generated method named `main`; `getPersistentInstance()` keeps one loader alive, which can affect class identity/redefinition behavior.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Makefile`
- Purpose: builds the mixed Java/JNI `jsynprog` test workload and wraps it as a collectable experiment target.
- Important symbols/config: `TARGETS = libcloop.so jsynprog.class`, JNI C++ source list, Java source list, inclusion of shared testsuite skeleton `../../lib/Makefile.skel`.
- Dependencies: external variables from `Makefile.skel` such as `CC`, `JAVAC`, `COLLECT`, `jdk_inc`, `SHAREDOPT`.
- Integration role: compiles the JNI shared library and Java classes, then runs `$(COLLECT)` on `jsynprog` to generate a profiling experiment directory.
- Risks: JNI header generation is assumed to already exist (`jsynprog.h` is in `HDRS` but no rule regenerates it); shared-library naming and JVM include flags rely on surrounding harness configuration.
- Study notes: the experiment target removes any preexisting experiment directory before recollecting.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Routine.java`
- Purpose: main synthetic Java workload class covering arithmetic loops, inner classes, allocation, recursion, array/vector ops, and syscall-heavy behavior.
- Important symbols/config: methods `add_int`, `add_double`, `has_inner_class`, `memalloc`, `recurse`, `recursedeep`, `bounce`, `array_op`, `vector_op`, `sys_op`; all use `jsynprog.Timer()`/`testtime` for duration-controlled execution.
- Dependencies: `jsynprog` static JNI timer API and standard Java collections.
- Integration role: provides varied profiling signatures for display tests: deep stacks, indirect recursion, GC pressure, system time, and collection operations.
- Risks: uses deprecated boxing patterns (`new Integer(...)`, `new Double(...)`); `vector_op` destructively removes elements and can fail if scaled beyond vector size assumptions; timing is wall-clock-based through JNI.
- Study notes: `memalloc` intentionally allocates aggressively without storing object arrays long-term, likely to provoke GC rather than model business logic.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Sub_Routine.java`
- Purpose: derived workload class that overrides `add_int` and adds sleep-based behavior.
- Important symbols/config: overridden `add_int`, helper `addcall`, `naptime`.
- Dependencies: extends `Routine`, references `jsynprog.Timer()` and `testtime`.
- Integration role: tests inheritance/override attribution and call stacks that bounce through subclass code.
- Risks: `naptime` prints during sleep loops, which can perturb timing; the declared native `cTimer()` is unused here.
- Study notes: `add_int` reduces work dramatically for `scale == 1`, making “slow” mode less pathological.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/check_results.pl`
- Purpose: compare collected accounting data and `er_print` output for the `jsynprog` display test.
- Important symbols/config: loads `acct.pm`, calls `readAcct`, `read_er_print_out`, `createDiff`, `set_retVal`.
- Dependencies: Perl, shared `acct.pm` test helper, two input files from harness arguments.
- Integration role: post-processing oracle for the synthetic workload’s expected report structure/timing buckets.
- Risks: hardcodes Perl path fallback to `/usr/dist/exe/perl`, which is environment-specific.
- Study notes: `@checkTime = (1, 2)` implies only selected timing columns/rows are validated, but the meaning lives in `acct.pm`.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/cloop.cc`
- Purpose: JNI native side for `jsynprog`, exposing timers and Java/C call-chain workloads.
- Important symbols/config: native exports `Java_jsynprog_Timer`, `cTimer`, `computeSet`, `JavaJavaC`, `JavaCC`, `JavaCJava`, `isJVMPI`; global `testtime`; helper `cfunc`.
- Dependencies: JNI, external `gethrtime/gethrvtime` from `mttest/gethrtime.c`, generated header `jsynprog.h`.
- Integration role: supplies high-resolution timing to Java and creates Java->C, Java->C->C, and Java->C->Java transitions for profiler validation.
- Risks: mixed JNI signature declarations use plain `int` for some parameters instead of `jint`; debug `fprintf` calls can perturb timing/output; `JavaCJava` depends on exact lookup of static `javafunc(I)I`.
- Study notes: `computeSet()` reads `SP_COLLECTOR_TEST_TIMER` and normalizes it to nanoseconds, which controls most loop durations across the Java test.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.h`
- Purpose: JNI header declaring the native ABI expected by `jsynprog.java`.
- Important symbols/config: exported JNI signatures for timer, compute, and cross-language call methods.
- Dependencies: `jni.h`.
- Integration role: C/C++ compilation contract for `cloop.cc`.
- Risks: comments show some signatures inconsistently (`JavaCJava` and `isJVMPI` comments mention extra parameters/`(I)V`-style text), so this file should be treated as generated API surface, not authoritative documentation.
- Study notes: if Java native method signatures change, this header and `cloop.cc` must be regenerated/updated together.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.java`
- Purpose: main driver for the synthetic Java/JNI profiling program and accounting log generator.
- Important symbols/config: native method declarations, global `testtime`, command-selection string, workload orchestration in `main`, accounting helpers `createAcct`, `printValue`, `recTime`, JNI loader `LoadJNILibrary`, and Java-side hot loop `javafunc`.
- Dependencies: `Routine`, `Sub_Routine`, `Launcher`, JNI library `libcloop.so`, standard IO/formatting classes.
- Integration role: central executable for the `jsynprog` display test. It selects workload subsets, records wall/CPU time per phase into `jsynprog.acct`, and exercises Java-only, JNI, recursion, allocation, and dynamic-loading paths.
- Risks: argument parsing reports `args[0]` for any unexpected argument rather than the offending token; many branches depend on substring matching in the `commands` string; library load path assumes current working directory.
- Study notes: acct output marks phases with `"X"` or `"Y"` to signal whether the checker should ignore them. `-fast` and `-slow` invert scale intuitively: `-fast` uses larger scale, presumably because timers, not iteration counts, bound runtime.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/Makefile`
- Purpose: builds and collects the multithreaded C test program.
- Important symbols/config: `FLAG = BOUND` vs commented `UNBOUND`, sources `gethrtime.c` and `mttest.c`, `-pthread`, shared `Makefile.skel` harness.
- Dependencies: external skeleton variables and an unshown `mttest.c`.
- Integration role: compiles a thread-behavior workload and runs it under `$(COLLECT)` to produce an experiment for display validation.
- Risks: behavior meaningfully changes with `BOUND`/`UNBOUND`, but the semantics live in the missing `mttest.c`; current file hardwires `BOUND`.
- Study notes: this directory also supplies the timer implementation reused by `jsynprog`’s JNI library.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/check_results.pl`
- Purpose: Perl oracle for `mttest` profiling output.
- Important symbols/config: custom `read_acct()` wrapper, `@checkTime = (1, 2, 3)`, special failure if `acct::Acct{"*"}` exists, then `read_er_print_out` and `createDiff`.
- Dependencies: Perl, `File::Basename`, shared `acct.pm`.
- Integration role: validates the experiment’s accounting and printed analyzer output after the multithreaded test runs.
- Risks: comments explicitly note poor documentation of checker semantics; relies on harness conventions from `acct.pm`.
- Study notes: the explicit `"Signal lost"` check suggests this test is sensitive to missed thread/signal accounting.

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/gethrtime.c`
- Purpose: portable-ish Linux timer utility implementation used by tests and JNI code to obtain monotonic and CPU-time clocks.
- Important symbols/config: `get_clock_rate`, `get_ncpus`, `gethrpxtime`, `gethrustime`, `gethrvtime`, `gethrtime`, plus underscore-suffixed wrappers for Fortran; architecture branches for SPARC/AArch64/Intel.
- Dependencies: POSIX clocks, `/proc/cpuinfo`, `times`, `getrusage`, `sysconf`.
- Integration role: provides the high-resolution timing primitives that `jsynprog` and potentially other display tests rely on for stable duration-controlled loops and CPU-time accounting.
- Risks: `/proc/cpuinfo` parsing is architecture-specific and incomplete (`Aarch64` gets neither special parsing nor explicit fallback beyond default 1000 MHz); return units vary by function and require caller discipline; globals `clock_rate`/`ncpus` are lazily initialized without locking.
- Study notes: `gethrtime()` prefers `CLOCK_MONOTONIC_RAW` when available; `gethrvtime()` is thread CPU time via `CLOCK_THREAD_CPUTIME_ID`, which matches its use for per-phase CPU accounting in Java tests.
