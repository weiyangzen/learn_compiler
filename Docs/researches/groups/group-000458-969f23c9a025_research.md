## `sources/binutils-gdb/gprofng/configure.ac`
Purpose: top-level Autoconf input for `gprofng`. It defines toolchain checks, feature toggles, target gating, optional Java profiling support, test/doc build conditions, and generated outputs (`Makefile`s and `config.h`).

Important symbols/configuration:
- `AC_INIT([gprofng], [BFD_VERSION])` pulls version from `../bfd/version.m4`.
- `GPROFNG_LIBADD` switches between `../../libiberty` and `../../libiberty/pic` based on shared-library mode, although `AC_DISABLE_SHARED` makes shared builds off by default.
- Warning-related vars: `gprofng_cflags`, `nolto_cflags`, `GPROFNG_NO_SWITCH_CFLAGS`; LTO is explicitly disabled with `-fno-lto` due to `PR32092`.
- Host gating sets `build_src` and `build_collector` only for Linux on `x86_64`, `i?86`, `aarch64`, and `riscv*`.
- `AC_ARG_ENABLE(gprofng-tools, ...)` can disable `src` even on supported hosts.
- Java profiling is controlled by `enable_gprofng_jp`, `jdk_inc`, `GPROFNG_BROKEN_JAVAC`, and `AC_DEFINE(GPROFNG_JAVA_PROFILING, 1, ...)`.
- libc detection preprocesses a generated `dummy.c` and defines `__MUSL_LIBC` when heuristics identify musl.
- `TCL_TRY` test conditional requires supported Tcl `try`, native build, and both `build_src`/`build_collector`.
- Docs require non-cross builds and `makeinfo >= 6.5`.

Dependencies:
- Autoconf/Automake/Libtool macros, `gl_PROG_BISON`, `AX_PTHREAD`, `AM_ZLIB`, GCC `enable.m4` helpers.
- External tools: `javac`, `java`, `expect`, `makeinfo`, `bash`, linker with `--as-needed` probing.
- Optional subdir integration: `libcollector`.

Integration role:
- Central build contract for the `gprofng` subtree.
- Decides whether collector/runtime pieces and CLI tools are even compiled.
- Exports substituted vars consumed by downstream `Makefile.am` / `Makefile.in`.

Risks:
- JDK discovery is Linux-specific (`include/linux`) and shell-heuristic-heavy (`readlink -f`, `dirname`), so nonstandard JDK layouts may silently disable Java profiling.
- Musl detection is heuristic and may misclassify uncommon libc/header environments.
- `build_man` is initialized `false` and never set `true` here, so `BUILD_MAN` appears permanently off in this file view.
- Cross builds lose docs and some tests by construction.

Study notes:
- Good file to map build-time feature flags to generated `config.h`.
- The supported-host case block is the clearest entry for understanding why `gprofng` features differ by architecture/platform.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/experiments/profile.sh`
Purpose: demonstration script that runs a `gprofng` collection session against the pthreads matrix-vector example, then prints several textual reports.

Important symbols/configuration:
- Workload params: `rows=4000`, `columns=2000`, `threads=2`.
- Experiment output dir: `exp_directory=experiment.$threads.thr.er`.
- Main collection command: `gprofng collect app -O $exp_directory $exe -m $rows -n $columns -t $threads`.
- Report commands show function overview, top-5 functions, source for `mxv_core`, and disassembly for `mxv_core`.

Dependencies:
- Requires `gprofng` in `PATH`.
- Requires executable `../experiments/mxv-pthreads` to exist and be executable.
- Script syntax uses C-shell style conditionals (`if (test ...) then`), so it depends on the invoking shell matching that style rather than POSIX `sh`.

Integration role:
- User-facing tutorial glue for the example program.
- Exercises the profiling CLI against a known workload and highlights symbol-level/source-level report paths.

Risks:
- No shebang; execution semantics depend on caller shell.
- Shell syntax is not Bourne-compatible despite looking like a shell script, so running it under `/bin/sh` or `bash` directly may fail.
- Overwrites/reuses a fixed experiment directory name for the chosen thread count.

Study notes:
- Useful for seeing the intended `gprofng` UX: collect first, then `display text` with different views.
- `mxv_core` is the chosen hotspot symbol, so the example code is shaped to make that function profile cleanly.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/Makefile`
Purpose: standalone hand-written build file for the pthreads example, separate from the main Autotools build.

Important symbols/configuration:
- Compiler flags: `-g -O -Wall -Werror=undef -Wstrict-prototypes`.
- Links with `-lm -lpthread`.
- Outputs binary to `../bindir/mxv-pthreads`; `install` copies it into `../experiments`.
- Object list spans `main.o`, `manage_data.o`, `workload.o`, `mxv.o`.
- `check` runs the installed copy from `$(EXPDIR)` with fixed args.

Dependencies:
- GCC toolchain, pthreads, libm, `ldd`, `/bin/cp`, `/bin/rm`.
- Shared header dependency on `mydefs.h`.

Integration role:
- Builds the sample workload consumed by `profile.sh`.
- Keeps example artifacts (`objects`, `bindir`, `experiments`) local to the example tree.

Risks:
- `check` assumes `install` already copied the executable into `../experiments`; otherwise it will fail.
- `ldd` in the link target makes the build Linux-centric.
- Uses recursive `make` in `veryclean`.

Study notes:
- This example is intentionally not wired into the repository-wide build system shown in `configure.ac`.
- Debug info is enabled, which aligns with the profiling/demo purpose.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/main.c`
Purpose: program entry point and orchestration for parallel matrix-vector multiplication, including CLI parsing, allocation, thread launch/join, validation, reporting, and cleanup.

Important symbols/configuration:
- Global `bool verbose;` is defined here and shared via `extern`.
- `main` drives helper functions: `get_user_options`, `allocate_data`, `init_data`, `get_workload_stats`, `determine_work_per_thread`, `driver_mxv`, `check_results`, `print_all_results`.
- Per-thread work is described through `thread_data_arguments[TID]`.
- Defaults in `get_user_options`: rows `2000`, columns `3000`, repeat count `200`, threads `1`, verbose `false`.
- Validation in `check_results` uses `TOL = 100 * DBL_EPSILON` and `SMALL = 100 * DBL_MIN`.

Dependencies:
- Pthreads for `pthread_create`/`pthread_join`.
- Helper modules from the same example.
- Standard math/float routines via `mydefs.h`.

Integration role:
- Central coordinator connecting data management, workload partitioning, and compute kernel execution.
- Defines the observable CLI behavior used by the profiling script.

Risks:
- `pthread_create`/`pthread_join` loop indices use `int`, while counts are `int64_t`; practical issue is low here but type mismatch exists.
- `check_results` allocates a marker array sized by `m`; on mismatch it prints every row, which can explode output for large matrices.
- Error handling exits immediately on many failures, so partial allocations are leaked on intermediate failure paths.
- `ref[i] = n*i;` in `init_data` is immediately overwritten later; indicates leftover/demo code rather than minimal implementation.

Study notes:
- The code is designed for profiler readability more than library quality.
- Work decomposition is row-based and each thread writes a disjoint `c[i]` slice, avoiding synchronization in the hot path.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/manage_data.c`
Purpose: allocation and initialization helpers for matrix/vector storage and thread bookkeeping.

Important symbols/configuration:
- `allocate_data` allocates `b`, `c`, `ref`, row-pointer array `A`, each row of `A`, `thread_data_arguments`, and `pthread_ids`.
- `init_data` seeds PRNG with fixed `srand48(2020L)`, sets `b[j]=1.0`, fills `A` with `drand48()`, initializes `c` to sentinel `-2022`, and computes `ref` as row sums.

Dependencies:
- Global `verbose`.
- C library allocation and `drand48`/`srand48`.

Integration role:
- Supplies deterministic input data so validation and profiling runs are reproducible.
- Encapsulates the example’s memory layout assumptions for the rest of the program.

Risks:
- `A` row pointer allocation uses `number_of_rows * sizeof(double)` instead of `sizeof(double *)`; on typical LP64 this happens to match, but it is type-incorrect and nonportable.
- On failure after some rows are allocated, earlier allocations are not cleaned up before `exit(-1)`.
- Per-row allocation makes the matrix non-contiguous, which can affect locality and profile shape.

Study notes:
- `b` being all ones is deliberate: the reference result becomes the sum of each matrix row.
- Deterministic random initialization makes profiler comparisons between runs easier.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/mxv.c`
Purpose: thread entrypoint and the core matrix-vector multiply kernel intended to be the primary profiling hotspot.

Important symbols/configuration:
- `driver_mxv(void *thread_arguments)` unpacks a `thread_data` record and repeats the kernel `repeat_count` times if `do_work` is true.
- `mxv_core(...)` is marked `__attribute__((noinline))` to keep it visible in call trees and prevent optimization from collapsing the repeat loop.
- Kernel computes `c[i] = sum_j A[i][j] * b[j]` for rows `row_index_start..row_index_end`.

Dependencies:
- `thread_data` from `mydefs.h`.
- Called by `pthread_create`.

Integration role:
- Encapsulates the CPU-intensive region that `profile.sh` later inspects by function name, source, and disassembly.
- Clean separation between orchestration and hot loop improves profiling pedagogy.

Risks:
- Parameters `m` and the return value cast usage are unused in `mxv_core`/`driver_mxv`; this is harmless but suggests simplified demo scaffolding.
- Shared input/output arrays are unsynchronized, relying entirely on non-overlapping row partitions; correctness depends on workload partitioning logic.

Study notes:
- `restrict` qualifiers on `A`, `b`, `c` advertise non-aliasing and may improve generated code.
- The `noinline` attribute is explicitly there for teaching/profiling visibility, not algorithmic need.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/mydefs.h`
Purpose: common header for the example, collecting system includes, thread-work struct definition, global state declaration, and function prototypes.

Important symbols/configuration:
- Include guard: `ALREADY_INCLUDED`.
- `struct thread_arguments_data` / `typedef ... thread_data` carry thread id, flags, row bounds, matrix dimensions, and pointers to `A`, `b`, `c`.
- Declares `mxv_core` as `noinline` in the prototype too.
- Declares shared global `extern bool verbose`.

Dependencies:
- Pulls in stdlib/stdio/stdint/stdbool/string/unistd/float/math/malloc/pthread headers.

Integration role:
- ABI contract between all source files in the example.
- Ensures the profiler-targeted kernel and thread entrypoint have consistent signatures across translation units.

Risks:
- Includes `<malloc.h>`, which is nonstandard and often unnecessary when `<stdlib.h>` is already included.
- Declares `void mxv(...)`, but no visible implementation exists in the provided files; either dead declaration or omitted source elsewhere.
- Guard name is very generic and could collide in larger codebases.

Study notes:
- This file shows the example’s data-sharing model: threads share matrix/vector pointers and differ only in row ranges.
- Good starting point for mapping the small example architecture before reading implementations.

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/src/workload.c`
Purpose: compute how rows are divided among threads and derive per-thread row index ranges.

Important symbols/configuration:
- `get_workload_stats` computes `rows_per_thread`, `remainder_rows`, and `active_threads`.
- If threads exceed rows, it caps useful work to one row per active thread and sets `active_threads = number_of_rows`.
- `determine_work_per_thread` distributes extra rows to the first `remainder_rows` threads.

Dependencies:
- Global `verbose`.
- Consumed by `main.c` before thread creation.

Integration role:
- Provides the non-overlap guarantee that makes the kernel race-free without locks.
- Shapes performance characteristics by choosing static contiguous row blocks.

Risks:
- `number_of_columns` parameter to `get_workload_stats` is unused.
- Load balancing is purely row-count based; it assumes each row costs roughly the same.
- No protection here against zero/negative inputs; safety depends on earlier CLI validation.

Study notes:
- The partitioning policy is simple block decomposition with front-loaded remainder handling.
- Because row blocks are contiguous, `c` writes are cache-friendly and source/disassembly views stay easy to interpret.

## `sources/binutils-gdb/gprofng/gp-display-html/Makefile.am`
Purpose: Automake source for generating and installing the `gprofng-display-html` script from a template.

Important symbols/configuration:
- `bin_SCRIPTS = gprofng-display-html` installs the generated script into `bindir`.
- `do_subst = sed -e 's/BINUTILS_VERSION/$(VERSION)/'` injects package version text.
- Build rule transforms `gp-display-html.in` into an executable script and marks it executable.

Dependencies:
- Automake, `sed`, `chmod`.
- `VERSION` supplied by configure-time substitution.

Integration role:
- Lightweight packaging layer for an HTML display helper in the `gprofng` toolset.
- Keeps the generated script version-synchronized with the enclosing package.

Risks:
- Only substitutes one token; if the template expects more configure-time data, this file will not provide it.
- `CLEANFILES` removes the generated script, so any local edits to the generated artifact are ephemeral.

Study notes:
- Minimal example of script generation inside the subtree.
- Useful contrast with compiled components: this path is pure template substitution, not compilation.

## `sources/binutils-gdb/gprofng/gp-display-html/Makefile.in`
Purpose: generated Automake output corresponding to `Makefile.am`, carrying the full configure-time variable surface and install/dist rules.

Important symbols/configuration:
- Exposes many `@...@` substitutions from `configure.ac`, including `GPROFNG_*`, `PTHREAD_*`, `jdk_inc`, `CLOCK_GETTIME_LINK`, `VERSION`.
- Retains the custom rule:
  - `gprofng-display-html: $(srcdir)/gp-display-html.in`
  - `$(do_subst) < ... > $@`
- Defines install path via `bindir` and `install-binSCRIPTS`.
- `am__configure_deps` ties regeneration back to `configure.ac` and the macro set.

Dependencies:
- Standard Automake install/dist machinery, `sed`, `awk`, shell utilities, top-level `config.status`.
- Generated from Automake 1.15.1.

Integration role:
- Concrete build artifact used by `make` after configuration.
- Shows how the HTML helper participates in the broader configured build despite being just a script.

Risks:
- As a generated file, direct edits are not durable and can diverge from `Makefile.am`.
- Large substitution surface means behavior depends heavily on prior `configure` results even though the local target is simple.

Study notes:
- Best read as evidence of configure-to-make propagation rather than handwritten logic.
- Comparing it with `Makefile.am` helps separate authored intent from generated build-system boilerplate.
