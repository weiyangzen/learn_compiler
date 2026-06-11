## `sources/binutils-gdb/sim/v850/simops.c`
- Purpose: main V850 simulator semantics file. It implements many `OP_*` instruction handlers, trace capture, trap/syscall emulation, integer/FPU helper routines, and MPU access checks.
- Important symbols: `type1_regs/type2_regs/type3_regs` encode register-list bit layouts for `prepare`/`push`/`pop`; `trace_input/trace_output/trace_result` serialize operand/result traces; `condition_met`, `Add32`, `Multiply64`, `divun`, `divn`, `v850_div*`, `v850_sh*`, `v850_sat*` are reusable arithmetic helpers.
- Dependencies: heavily relies on macros and globals from [`v850-sim.h`](sources/binutils-gdb/sim/v850/v850-sim.h), especially `State`, `PC`, `PSW`, `OP[]`, `load_mem`, `store_mem`; uses simulator core APIs like `sim_core_read_*`, `sim_engine_halt`, `sim_io_*`; trap 31 dispatches constants from `target-newlib-syscall.h`; also uses `libiberty` allocators/helpers.
- Integration role: this is the execution core behind the old semantic table style. Each `OP_*` returns instruction length in bytes, mutates architectural state directly, and depends on decode having already populated `OP[]`.
- Risks: file-local/global state assumes a single CPU in several places (`CPU` macro, trace globals, `simulator` global); many behaviors are macro-driven and implicit; trap/syscall support bridges simulated code to host I/O and host syscalls, so host ABI details leak in.
- Visible correctness hazards: `condition_met()` has no explicit `case 0x5`, so code `0x5` falls into `0x6`; `v850_sar/shl/shr()` compute carry with shifts that are unsafe when shift count is zero; `mpu_*_mem_test()` compares some ranges against `...L` twice instead of visible `...U`, which looks suspicious; `stat/fstat` marshalling is explicitly described as “wild-assed guesses”, so target layout compatibility is fragile.
- Study notes: the instruction handlers follow repeatable patterns: trace input, compute result/flags, write registers/memory, update `PSW`, trace output. The helper functions near the bottom are the cleaner entry points if you want architecture behavior without decode boilerplate.

## `sources/binutils-gdb/sim/v850/simops.h`
- Purpose: declaration surface for `simops.c` and related V850 semantic helpers.
- Important symbols: flat prototype list of `OP_*` handlers; memory helpers `load_data_mem`/`store_data_mem`; arithmetic/FPU/exception/MPU helpers such as `Add32`, `update_fpsr`, `SignalExceptionFPE`, `v850_div*`, `v850_sh*`, `v850_sat*`.
- Dependencies: includes `sim-fpu.h`, and assumes `SIM_DESC`, `address_word`, and `uint32_t` are already available through surrounding includes.
- Integration role: shared contract between the simulator core and any code that dispatches or reuses semantic helpers; [`v850-sim.h`](sources/binutils-gdb/sim/v850/v850-sim.h) includes it so these APIs become part of the architecture layer.
- Risks: the long manually maintained prototype list can drift from `simops.c`; the header is not self-contained, so include ordering matters.

## `sources/binutils-gdb/sim/v850/v850-sim.h`
- Purpose: central architecture header for the V850 simulator. It defines simulator CPU/register state, legacy decode compatibility macros, special-register aliases, sign-extension helpers, tracing macros, and helper declarations.
- Important symbols: `struct simops` opcode table entry; `v850_regs` and `struct v850_sim_cpu`; global `simulator`; legacy decode buffer `OP[4]`; compatibility macros `SAVE_1/SAVE_2/COMPAT_1/COMPAT_2`; register aliases like `PC`, `SP`, `PSW`, `EIPC`; FPU/MPU register bitfields and status macros; `enum op_types`.
- Dependencies: includes [`simops.h`](sources/binutils-gdb/sim/v850/simops.h); assumes simulator framework types/macros like `SIM_DESC`, `STATE_CPU`, `CPU_ARCH_DATA`, tracing helpers, `BIT32`, and `UNSIGNED64` exist elsewhere.
- Integration role: this is the bridge between generic simulator infrastructure and V850-specific semantics. `simops.c` is effectively written against this macro API rather than raw structs.
- Risks: extensive macro aliasing hides reads/writes and hardwires CPU 0 in old-style helpers; compatibility macros show the codebase still carries a legacy semantic-table path; some macros reference symbols not visible here (`State.MD`, `MOD_E`, `MOD_S`), so correctness depends on broader include context.
- Study notes: understanding this file first makes `simops.c` much easier to read. Most architectural side effects are just writes through these aliases.

## `sources/binutils-gdb/src-release.sh`
- Purpose: top-level release engineering script for producing `gas`, `binutils`, `gold`, `gdb`, and `sim` release tarballs from the monorepo.
- Important symbols/configuration: tool variables (`BZIPPROG`, `XZPROG`, `SHA256PROG`, etc.); support-file manifests `DEVO_SUPPORT` and `ETC_SUPPORT`; `getver`, `clean_sources`, `do_proto_toplev`, `do_sha256sum`, `do_tar`, compressor helpers, and per-release functions like `binutils_release()` and `sim_release()`.
- Dependencies: Bash, `git`, autotools-generated `configure`/`Makefile.in`, `make`, `msgfmt`, `tar`, selected compressors, and package-specific version scripts like `create-version.sh`.
- Integration role: assembles a release staging tree by configuring the repo, generating `diststuff/info`, symlinking only selected directories/files into `proto-toplev`, adding checksums, then creating compressed tarballs.
- Risks: `clean_sources()` refuses any tracked changes and then runs `git clean -fdx`, so it is intentionally destructive to untracked files; the script edits top-level `Makefile.in` and `configure.ac` in-place after cleaning; the `eval` used while walking `git ls-tree` makes path handling brittle if odd filenames appear.
- Study notes: the release split is manifest-driven, not generated from dependency analysis. `sim_release()` notably reuses `gdb` versioning (`verdir=gdb`) and includes a targeted subset of dirs rather than the full tree.

## `sources/binutils-gdb/zlib/CMakeLists.txt`
- Purpose: standalone CMake build for bundled zlib, producing shared/static libraries plus optional examples/tests.
- Important symbols/configuration: project version `1.3.1`; `ZLIB_BUILD_EXAMPLES`; install path cache vars; feature probes `HAVE_OFF64_T`, `HAVE_FSEEKO`, `Z_HAVE_UNISTD_H`; generated files `zlib.pc` and `zconf.h`; targets `zlib` and `zlibstatic`.
- Dependencies: CMake check modules (`CheckTypeSize`, `CheckFunctionExists`, etc.), zlib source files, optional Windows resource `win32/zlib1.rc`, and Unix linker version script `zlib.map`.
- Integration role: parallel build system to the autotools setup in the same directory, suitable for consumers that want normal CMake packaging and example binaries.
- Risks: it always defines both shared and static targets regardless of `BUILD_SHARED_LIBS`; out-of-source builds may rename a source-tree `zconf.h` to `zconf.h.included`; `include_directories(${CMAKE_SOURCE_DIR})` is broad and can leak unrelated top-level headers into builds.
- Study notes: example/test targets are lightweight smoke coverage only. The install/export story is simple `.pc`/headers/libraries, not a modern CMake package config.

## `sources/binutils-gdb/zlib/Makefile.am`
- Purpose: zlib’s automake source definition inside the larger binutils/gdb build.
- Important symbols/configuration: `ZLIB_SOURCES`; conditional `TARGET_LIBRARY` switch between `libz_convenience.la` and installed `libz.a`; `AM_CFLAGS = $(CET_FLAGS)`; `AM_MAKEFLAGS` variable forwarding workaround; inclusion of `../multilib.am`.
- Dependencies: automake/libtool conditionals, top-level config variables, and multilib machinery from the parent tree.
- Integration role: integrates zlib either as a convenience library for in-tree linking or as a target-side archive under `toolexeclibdir`, fitting the cross-toolchain build model.
- Risks: duplicated variable forwarding in `AM_MAKEFLAGS` is easy to let drift; source list includes generated/configured headers, so generation order matters; this build path does not model the shared-library/examples setup from CMake.
- Study notes: this file is the human-maintained source of truth; [`Makefile.in`](sources/binutils-gdb/zlib/Makefile.in) is its generated expansion.

## `sources/binutils-gdb/zlib/Makefile.in`
- Purpose: generated automake build script for zlib after expanding `Makefile.am` plus configure substitutions.
- Important symbols/configuration: concrete rules for `libz.a` or `libz_convenience.la`; dependency-tracking machinery (`DEPDIR`, `depcomp`); `dist`, `distcheck`, install/uninstall targets; multilib passthrough targets (`all-multi`, `install-multi`, etc.).
- Dependencies: `configure` substitutions, libtool, depcomp, top-level helper scripts, and `../multilib.am`.
- Integration role: this is what `make` actually consumes in the autotools build; it wires zlib into the broader recursive/multilib build and packaging flow.
- Risks: generated file, so manual edits are not durable; large duplicated compile rules increase noise during review; embedded tool versions are fixed to automake 1.15.1-era output.
- Study notes: if behavior looks odd here, the durable fix is almost always in `Makefile.am` or upstream m4/configure inputs, not in this file.

## `sources/binutils-gdb/zlib/acinclude.m4`
- Purpose: local m4 shim that pulls in extra macros for zlib’s autotools setup.
- Important symbols/configuration: `sinclude(../config/mmap.m4)`, `sinclude(../config/no-executables.m4)`, `sinclude(../libtool.m4)`; the inert `ifelse(yes,no,[ ... AM_PROG_LIBTOOL ... ])` block.
- Dependencies: parent-tree config macros and libtool m4 support.
- Integration role: feeds `aclocal` with the extra macros zlib needs while keeping the subdir build aligned with the top-level binutils/gdb macro set.
- Risks: the `ifelse(yes,no,...)` trick is non-obvious; it appears designed for aclocal/automake macro discovery rather than normal expansion, so it is easy to misread or accidentally “simplify” incorrectly.
- Study notes: this file contains build-system plumbing, not project-specific feature logic.

## `sources/binutils-gdb/zlib/aclocal.m4`
- Purpose: generated aclocal macro bundle used to build `configure` for zlib.
- Important symbols/configuration: automake/autoconf support macros like `AM_INIT_AUTOMAKE`, `_AM_DEPENDENCIES`, `AM_SILENT_RULES`, `_AM_PROG_TAR`; tail `m4_include(...)` lines pull in parent-tree config macros and `acinclude.m4`.
- Dependencies: generated against autoconf 2.69 and automake 1.15.1, plus the included `../config/*.m4`, libtool macros, and local `acinclude.m4`.
- Integration role: provides the actual macro definitions that `autoconf` expands when generating zlib’s `configure`.
- Risks: generated artifact with version-coupled behavior; the file warns about autoconf-version mismatch; reviewing it for project intent is high-noise because most content is generic toolchain machinery.
- Study notes: useful mainly to confirm which macro set/version the bundled zlib build expects.

## `sources/binutils-gdb/zlib/adler32.c`
- Purpose: implementation of Adler-32 checksum calculation and checksum combination for zlib streams.
- Important symbols: constants `BASE` and `NMAX`; loop-unrolling macros `DO1/DO2/DO4/DO8/DO16`; modulo helpers `MOD`, `MOD28`, `MOD63`; public APIs `adler32_z`, `adler32`, `adler32_combine`, `adler32_combine64`.
- Dependencies: `zutil.h` for zlib types/macros (`uLong`, `Bytef`, `z_size_t`, `ZEXPORT`, `Z_NULL`, `z_off64_t`).
- Integration role: low-level checksum primitive used by the compression library and by callers that need streaming or combined checksum support.
- Risks: performance-sensitive arithmetic relies on 32-bit overflow bounds documented in comments; `NO_DIVIDE` path changes modulo strategy for platforms without fast division; negative `len2` in combine returns `0xffffffffUL` as an error clue rather than a normal checksum.
- Study notes: the implementation is optimized around batching modulo reductions with `NMAX`; `adler32_combine_` is the key routine if you want to understand checksum concatenation.

## `sources/binutils-gdb/zlib/compress.c`
- Purpose: convenience buffer-to-buffer compression wrappers layered on the streaming deflate API.
- Important symbols: `compress2()` does the real work, chunking `avail_in`/`avail_out` through a `z_stream`; `compress()` fixes the compression level to `Z_DEFAULT_COMPRESSION`; `compressBound()` provides a caller sizing heuristic.
- Dependencies: `zlib.h` and the deflate API (`deflateInit`, `deflate`, `deflateEnd`), plus zlib integer types.
- Integration role: exposes the simple public API for one-shot memory compression without forcing callers to manage a full streaming state machine.
- Risks: output buffer sizing is caller-sensitive; `compressBound()` is only tied to the default `deflateInit()` settings noted in the comment; chunking through `uInt max` is necessary for large buffers and should not be removed casually.
- Study notes: this file is intentionally thin. For algorithmic behavior, the interesting code is in the deflate implementation, not here.
