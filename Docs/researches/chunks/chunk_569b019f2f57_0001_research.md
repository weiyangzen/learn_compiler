# Chunk Research: chunk_569b019f2f57_0001

Source path: `sources/gcc/configure`  
Line range: 1-9804

## Scope

This chunk covers the generated Autoconf 2.69 prologue and the first large portion of the GCC top-level `configure` main body. It initializes portable shell behavior, parses command-line options, discovers the source tree and canonical build/host/target triples, constructs the initial build directory lists, filters unsupported host/target modules, probes host compilers and language tools, validates bootstrap/PGO modes, and begins dependency setup for GMP/MPFR/MPC, isl/Graphite, LTO, linker plugin flags, and host PIE.

The chunk ends mid-branch in `--enable-host-pie` processing at line 9804, so host PIE finalization and later feature handling continue outside this chunk.

## Exposed Configure Interface

The generated script accepts the standard Autoconf interface: `--help`, `--help=short`, `--help=recursive`, `--version`, `--quiet/--silent`, `--cache-file`, `--config-cache`, `--no-create`, `--no-recursion`, `--srcdir`, installation directory options, `--program-prefix`, `--program-suffix`, `--program-transform-name`, and system type options `--build`, `--host`, and `--target`.

GCC-specific options registered in this chunk include:

- Directory/package controls: `--with-build-libsubdir`, `--with-system-zlib`, `--with-zstd`, `--with-mpc`, `--with-mpc-include`, `--with-mpc-lib`, `--with-mpfr`, `--with-mpfr-include`, `--with-mpfr-lib`, `--with-gmp`, `--with-gmp-include`, `--with-gmp-lib`, `--with-isl`, `--with-isl-include`, `--with-isl-lib`.
- Link/bootstrap controls: `--enable-bootstrap`, `--enable-pgo-build[=lto]`, `--with-stage1-libs`, `--with-stage1-ldflags`, `--with-boot-libs`, `--with-boot-ldflags`, `--with-static-standard-libraries`.
- Linker/binutils controls: `--enable-gold`, `--enable-ld`, `--enable-gprofng`, `--enable-compressed-debug-sections`, `--enable-default-compressed-debug-sections-algorithm`, `--enable-lto`, `--enable-linker-plugin-configure-flags`, `--enable-linker-plugin-flags`.
- Runtime/library controls: `--enable-year2038`, `--enable-libquadmath`, `--enable-libquadmath-support`, `--enable-libada`, `--enable-libgm2`, `--enable-libga68`, `--enable-libssp`, `--enable-libstdcxx`, and implicit non-registered checks for variables such as `enable_libgomp`, `enable_libatomic`, `enable_libitm`, `enable_libsanitizer`, `enable_libvtv`, `enable_libphobos`, `enable_libgcobol`, `enable_libgo`, and `enable_gdbserver`.
- Offload controls: `--enable-as-accelerator-for`, `--enable-offload-targets`, `--enable-offload-defaulted`.
- Later options are registered but mostly continue beyond this chunk: `--enable-host-pie`, `--enable-host-shared`, `--enable-libgdiagnostics`, `--enable-stage1-languages`, `--enable-objc-gc`, `--enable-algol68-gc`, `--with-target-bdw-gc`, `--with-gcc-major-version-only`, `--with-build-sysroot`, `--with-debug-prefix-map`, `--with-build-config`, `--enable-vtable-verify`, `--enable-serial-configure`, `--with-build-time-tools`, `--enable-maintainer-mode`, `--enable-stage1-checking`, and `--enable-werror`.

Influential environment/configure variables captured as precious include `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CXX`, `CXXFLAGS`, `CCC`, `build_configargs`, `host_configargs`, `target_configargs`, host tools (`AR`, `AS`, `LD`, `NM`, `RANLIB`, etc.), and target tools (`CC_FOR_TARGET`, `CXX_FOR_TARGET`, `GCC_FOR_TARGET`, `GFORTRAN_FOR_TARGET`, `A68_FOR_TARGET`, `GOC_FOR_TARGET`, `GDC_FOR_TARGET`, `GM2_FOR_TARGET`, binutils-style target tools).

## Shell and Autoconf Runtime

Lines 1-559 are standard Autoconf/M4sh runtime:

- Normalizes Bourne-like shell behavior for zsh and POSIX shells.
- Sets robust `as_echo`/`as_echo_n` implementations with fallbacks for broken `printf`/`echo`.
- Determines `PATH_SEPARATOR`, `IFS`, `$0`/`as_myself`, `SHELL`, and a usable `CONFIG_SHELL`; may re-exec itself under a better shell.
- Sanitizes environment variables known to interfere with configure (`BASH_ENV`, `ENV`, `MAIL`, `MAILPATH`, `CDPATH`, `CLICOLOR_FORCE`, `GREP_OPTIONS`).
- Defines portable helper APIs:
  - `as_fn_unset`
  - `as_fn_set_status`
  - `as_fn_exit`
  - `as_fn_mkdir_p`
  - `as_fn_executable_p`
  - `as_fn_append`
  - `as_fn_arith`
  - `as_fn_error`
- Detects core filesystem helpers and shell conventions: `expr`, `basename`, `dirname`, `$LINENO` support, `ECHO_C/N/T`, symlink command `as_ln_s`, `mkdir -p`, and variable-name transformation sed expressions.

Autoconf then initializes package identity and substitutions (lines 560-936). The package identity fields are empty in this generated top-level configure, while `ac_subst_vars` enumerates all Makefile/config.status output variables this chunk and later chunks will populate. `ac_subst_files` registers makefile fragments such as `host_makefile_frag` and `target_makefile_frag`.

## Option Parsing and Source Discovery

Lines 937-1468 implement generic option parsing:

- Maps `--enable-*` and `--with-*` names to shell variables after validating names and translating `[-+.]` to `_`.
- Tracks unrecognized package options in `ac_unrecognized_opts`, honoring `--disable-option-checking` or `--enable-option-checking=fatal`.
- Assigns directory defaults and rejects non-absolute directory values except `NONE`/empty prefixes.
- Sets legacy `build`, `host`, and `target` from aliases before canonicalization and derives initial `cross_compiling` state if `--host` differs from `--build`.
- Validates `pwd`, locates `srcdir`, requires `move-if-change` as the unique source-tree marker, forbids spaces in `srcdir`, and collects immediate subdirectories with `*/configure`.
- Saves precious environment variables into `ac_env_*` and `ac_cv_env_*` cache variables.

Help handling (roughly lines 1478-1838) prints long/short/recursive help. Recursive help walks `ac_subdirs_all`, computes per-subdir build/source paths, and delegates to `configure.gnu` or `configure` where present. `--version` prints the Autoconf-generated version block.

## Compiler Probe APIs and Logging

Lines 1840-2047 define compile/link/preprocess probe helpers:

- `ac_fn_c_try_compile`
- `ac_fn_cxx_try_compile`
- `ac_fn_cxx_try_link`
- `ac_fn_c_try_link`
- `ac_fn_c_try_cpp`

Each helper writes attempted commands to `config.log` FD 5, captures stderr in `conftest.err`, honors warning-as-error flags (`ac_c_werror_flag`, `ac_cxx_werror_flag`, `ac_c_preproc_warn_flag`), validates expected output files, logs failing test programs, cleans platform-specific byproducts like `.dSYM` and PGI IPA files, and returns a shell status via `as_fn_set_status`.

Lines 2048-2388 create and maintain `config.log`, write platform diagnostics, record and quote configure arguments, install cleanup traps, initialize `confdefs.h`, load `config.site`, load/create the cache file, and reject cache reuse when precious variables changed since the previous run.

## Main Control Flow

The GCC-specific main body starts at line 2390.

1. `TOPLEVEL_CONFIGURE_ARGUMENTS` is reconstructed from the original command line with quoting suitable for propagation through make and sub-configures.
2. The script searches for `install-sh`, `install.sh`, or `shtool` in `srcdir`, `srcdir/..`, and `srcdir/../..`, then sets `ac_config_guess`, `ac_config_sub`, and `ac_configure`.
3. Build, host, and target triples are canonicalized through `config.guess`/`config.sub`, split into CPU/vendor/OS components, and saved in canonical and noncanonical forms.
4. Program name transformation is derived from target alias and prefix/suffix settings.
5. Portable build tools are discovered: BSD-compatible `install`, hard link `LN`, symlink/copy fallback `LN_S`, non-truncating `SED`, and `AWK`.
6. Source/build directory variables are normalized (`srcpwd`, `topsrcdir`, `srcdir=.` for in-tree builds).
7. Initial module lists are created, then progressively removed or extended according to options, host, target, and support probes.

## Directory and Module State

Initial directory categories are established at lines 2890-2954:

- `build_libs`: `build-libiberty build-libcpp`
- `build_tools`: `build-texinfo build-flex build-bison build-m4 build-fixincludes`
- `host_libs`: `gettext libiberty opcodes bfd readline tcl tk itcl libgui zlib libbacktrace libcpp libcody libdecnumber gmp mpfr mpc isl libiconv libctf libsframe libgrust`
- `host_tools`: `texinfo flex bison binutils gas ld fixincludes gcc cgen sid sim gdb gdbserver gprof etc expect dejagnu m4 utils guile fastjar gnattools libcc1 gm2tools gotools c++tools`
- `target_libraries`: `target-libgcc`, `target-libbacktrace`, `target-libgloss`, `target-newlib`, `target-libgomp`, `target-libatomic`, `target-libitm`, `target-libstdc++-v3`, `target-libsanitizer`, `target-libvtv`, `target-libssp`, `target-libquadmath`, `target-libgfortran`, `target-libffi`, `target-libobjc`, `target-libgcobol`, `target-libada`, `target-libgm2`, `target-libga68`, `target-libgo`, `target-libgrust`, `target-libphobos`, `target-zlib`
- `target_tools`: `target-rda`

These become `build_configdirs`, `configdirs`, and `target_configdirs`. Later chunks will consume the filtered values for recursive configuration and Makefile output.

Key state variables initialized or mutated in this chunk:

- Topology: `build`, `host`, `target`, `build_cpu/vendor/os`, `host_cpu/vendor/os`, `target_cpu/vendor/os`, `build_noncanonical`, `host_noncanonical`, `target_noncanonical`.
- Build layout: `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, `topsrcdir`, `srcpwd`.
- Directory filtering: `skipdirs`, `noconfigdirs`, `unsupported_languages`, `libgloss_dir`.
- Linker/tool choices: `use_gnu_ld`, `use_gnu_as`, `ENABLE_GOLD`, `ENABLE_LD`, `default_ld`, `build_lto_plugin`.
- Compiler capability state: `GCC`, `GXX`, `EXEEXT`, `OBJEXT`, `HAVE_CXX14`, `HAVE_CXX14_FOR_BUILD`, `have_static_libs`, `have_gnat`, `have_gdc`, `have_cargo`, `do_compare`.
- Dependency state: `require_gmp`, `require_mpc`, `have_gmp`, `gmplibs`, `gmpinc`, `isllibs`, `islinc`, `gcc_cv_isl`, `graphite_requested`.
- Bootstrap/PGO/link flags: `enable_bootstrap`, `enable_pgo_build`, `PGO_BUILD_GEN_CFLAGS`, `PGO_BUILD_USE_CFLAGS`, `PGO_BUILD_LTO_CFLAGS`, `stage1_libs`, `stage1_ldflags`, `poststage1_libs`, `poststage1_ldflags`.

## Host/Target Filtering

The filtering logic is mostly additive: modules begin in `configdirs`/`target_configdirs`, and later cases append names to `skipdirs` or `noconfigdirs`.

Notable filters in this chunk:

- `--without-gnu-ld` removes `ld gold`; `--without-gnu-as` removes `gas`.
- `--with-system-zlib` prevents configuring bundled `zlib`; `--with-system-readline` prevents bundled `readline`.
- `--without-x` skips `tk itcl libgui` and disables `gdbtk`.
- Native host=target builds skip cross-only `target-libgloss target-newlib target-opcodes`.
- `--with-newlib` can force `target-newlib` back in; `--without-newlib` skips it.
- `--enable-gold` only adds `gold` for ELF-like targets and a limited set of supported architectures; invalid values error.
- `--enable-ld=no` removes `ld`, warning if gold is also not enabled.
- `gprofng` is added only for selected Linux targets, excluding musl.
- Several library options suppress tools/libraries: `--disable-libquadmath`, `--disable-libada`, `--disable-libgm2`, `--disable-libstdcxx`, and target-specific libgomp/libssp/libffi/libgo/libobjc/libquadmath/newlib/libgloss rules.
- Optional support files are sourced from subprojects when present:
  - `${srcdir}/libatomic/configure.tgt`
  - `${srcdir}/libitm/configure.tgt`
  - `${srcdir}/libsanitizer/configure.tgt`
  - `${srcdir}/libvtv/configure.tgt`
  - `${srcdir}/libphobos/configure.tgt`
  - `${srcdir}/libgcobol/configure.tgt`
  - `${srcdir}/gdbserver/configure.srv`
- Language defaults mark `ada`, `c++`, `objc`, `d`, `fortran`, `cobol`, and `go` unsupported on selected target/host combinations unless explicitly enabled in `enable_languages`.
- A broad target `case` removes unsupported tools/libraries for Darwin, AIX, HP-UX, VMS, Cygwin, MinGW, AVR, BPF, NVPTX, AMDGCN, WASM, LoongArch non-Linux, and many legacy embedded targets.
- If `target-newlib` is disabled, `target-libgloss` is also disabled because libgloss depends on newlib headers.

## Compiler and Language Probes

The script discovers host C and C++ compilers with target-prefixed names first, then unprefixed fallbacks. If cross-compiling and an unprefixed tool is selected, it warns once using `ac_tool_warned`.

C compiler probing:

- Finds `CC` among `${host}-gcc`, `gcc`, `${host}-cc`, `cc`, and `cl.exe`.
- Fails hard if no acceptable C compiler exists.
- Determines C compiler version, executable suffix, object suffix, whether compiled programs can run, GNU C compiler status, default `CFLAGS`, and flags for ISO C89/C99 acceptance.

C++ compiler probing:

- Uses `CCC` if set; otherwise searches for `${host}-g++`, `${host}-c++`, `g++`, `c++`, `gpp`, `aCC`, `CC`, `cxx`, `cc++`, `cl.exe`, `FCC`, `KCC`, `RCC`, `xlC_r`, and `xlC`.
- Determines GNU C++ status and default `CXXFLAGS`.
- If using GCC, obtains an absolute linker from `$CC -print-prog-name=ld` when `LD` is unset.
- Tests whether `g++` can link with `-static-libstdc++ -static-libgcc` and records `have_static_libs`.

Language/tool checks:

- Finds `gnatbind` and `gnatmake`, then tests whether the C compiler driver accepts Ada by compiling a small `conftest.adb`; sets `have_gnat`.
- Finds `ga68` into `A68`.
- Finds `gdc` and compiles `conftest.d`; sets `have_gdc`.
- Finds `cargo`; sets `have_cargo`.
- Determines `do_compare`, the command used to compare bootstrapped objects while skipping 16 bytes, by probing available `cmp` behavior.

Bootstrap/C++14 behavior:

- `--enable-bootstrap` defaults to yes only when GCC sources are present and `build == host == target`; otherwise no.
- Explicit bootstrap without compiler sources errors; bootstrapping cross compilers warns.
- If bootstrapping with GNU C++, `CXX` is forced to include `-std=c++14`.
- Otherwise, when GCC sources are present, a generated AX-style probe requires C++14 support, first by default and then through switches like `-std=gnu++14`, `-std=gnu++1y`, `-std=c++14`, `+std=c++14`, and `-h std=c++14`.
- For Canadian/cross build scenarios where `build != host`, it repeats the C++14 probe for `CXX_FOR_BUILD`, saving results as `HAVE_CXX14_FOR_BUILD`.

## PGO, Objdir, GMP/MPFR/MPC, isl, and LTO

PGO:

- `--enable-pgo-build` defaults to `no`.
- PGO is allowed only when not building compiler sources and in a native configuration.
- If enabled, the C compiler must accept `-fprofile-generate`; `-fprofile-use` is then recorded.
- If `--enable-pgo-build=lto`, the script tests `-flto=jobserver -ffat-lto-objects`, warning and disabling LTO PGO flags if unsupported.

Libtool object directory:

- Probes whether `.libs` can be created, otherwise uses `_libs`.
- Writes `LT_OBJDIR` to `confdefs.h`.

GMP/MPFR/MPC:

- Requires GMP for GCC sources, and for GDB unless GDB is disabled.
- Requires MPC when GCC sources are present.
- Builds `gmplibs` in dependency order (`-lmpc -lmpfr -lgmp` when MPC required) and accumulates `gmpinc`.
- Honors explicit `--with-{mpc,mpfr,gmp}`, `--with-*-include`, and `--with-*-lib`.
- If in-tree `mpc`, `mpfr`, or `gmp` directories exist and no explicit paths are given, it sets build-tree include/library paths and assumes version suitability without link testing because the libraries are not yet built.
- Otherwise, hard-minimum header checks enforce GMP 4.2.3+, MPFR 3.1.0+, and MPC 0.8.0+; recommended checks mark GMP 4.3.2+, MPFR 3.1.6+, and MPC 0.8.1+ as fully okay, with older hard-minimum versions reported as "buggy but acceptable".
- Library link tests verify selected MPFR and MPC APIs.
- Failure is fatal with GCC/GDB-specific prerequisite messages.

Stage and bootstrap link flags:

- `--with-stage1-libs`, `--with-stage1-ldflags`, `--with-boot-libs`, and `--with-boot-ldflags` accept explicit string values; `yes`/`no` are treated as empty values.
- `--with-static-standard-libraries=auto` follows `have_compiler`.
- Stage 1 defaults to `-static-libstdc++ -static-libgcc` only if static support was proven and no explicit stage1 libs are provided.
- Post-stage1 defaults to static libstdc++/libgcc when no explicit boot libs are provided.
- Darwin targets may append `-nodefaultrpaths` according to `enable_darwin_at_rpath`.

isl/Graphite:

- `--without-isl` disables Graphite checks.
- Explicit `--with-isl`, `--with-isl-include`, and `--with-isl-lib` set `islinc`/`isllibs`.
- In-tree `isl` supplies build-tree paths and disables version checking.
- When enabled, the version check links against `isl_options_set_schedule_serialize_sccs`, requiring isl 0.15 or later.
- If the user explicitly requested isl and no usable isl is found, configure errors; otherwise it clears `islinc/isllibs` and adds `isl` to `noconfigdirs`.

LTO:

- `--enable-lto` defaults to yes and tracks `default_enable_lto=yes`.
- `target_elf` is derived from target patterns; ELF targets always build `lto-plugin`.
- On non-ELF targets, default LTO remains enabled only for Darwin 9/12-style, Cygwin, MinGW, and DJGPP patterns; explicit unsupported non-ELF `--enable-lto=yes` errors.
- On non-ELF targets, only Cygwin/MinGW set `build_lto_plugin=$enable_lto`.
- Linker plugin configure/build flags are copied into `extra_linker_plugin_configure_flags` and `extra_linker_plugin_flags`.

## Dependencies

External programs and shell tools used in this chunk include `sh`, `sed`, `expr`, `tr`, `grep`, `diff`, `cmp`, `sort`, `hostname`, `uname`, `ls`, `pwd`, `mkdir`, `rm`, `mv`, `cp`, `ln`, `cat`, `tail`, `install` variants, C/C++ compilers, Ada/D/Algol68/Cargo tools, and target/binutils tools via environment variables.

Repository/source-tree dependencies include:

- Top-level marker: `move-if-change`.
- Auxiliary scripts: `install-sh`, `install.sh`, or `shtool`; `config.guess`; `config.sub`.
- Optional subproject support files: `libatomic/configure.tgt`, `libitm/configure.tgt`, `libsanitizer/configure.tgt`, `libvtv/configure.tgt`, `libphobos/configure.tgt`, `libgcobol/configure.tgt`, `gdbserver/configure.srv`.
- Optional in-tree libraries: `gmp`, `mpfr/src`, `mpc/src`, `isl`.
- Host makefile fragments under `config/`, e.g. `config/mh-djgpp`, `config/mh-cygwin`, `config/mh-mingw`, `config/mh-alpha-linux`, `config/mh-pa`, `config/mh-darwin`, and `config/mh-ppc-aix`.

Generated/intermediate files include `config.log`, `confdefs.h`, `conftest*`, `.libs`/`_libs`, temporary comparison files `t1`/`t2`, and per-test language files such as `conftest.adb` and `conftest.d`.

## Risks and Edge Cases

- The file is generated Autoconf output; direct edits risk being overwritten by regeneration and can desynchronize from `configure.ac`/m4 sources.
- Option parsing uses shell `eval` in standard Autoconf patterns. Names are validated, but values still require careful quoting because they flow into compiler, linker, and sub-configure command lines.
- Cache reuse is deliberately strict for precious variables. Changing `CC`, `CFLAGS`, tool variables, or target tools between runs can force a fatal cache-corruption message.
- `srcdir` paths containing spaces are rejected outright.
- Out-of-tree builds fail if the source tree contains a stale `host-${host_noncanonical}` directory.
- The directory filter model is order-sensitive string manipulation. Duplicate entries in `configdirs`, `build_configdirs`, or `target_configdirs` are explicitly warned in comments as potentially causing circular dependencies.
- Several feature decisions source shell fragments from subdirectories. Those fragments can mutate `UNSUPPORTED`, `VTV_SUPPORTED`, `LIBPHOBOS_SUPPORTED`, and related state in subshells; failures or missing files change which directories are configured.
- In-tree GMP/MPFR/MPC/isl paths skip version checks because libraries are not built yet. This is necessary for combined builds but can hide stale in-tree dependencies until later build stages.
- C++14 probe code is large and repeated for host/build compilers; small quoting or flag-state errors here can affect bootstrap feasibility.
- Non-ELF LTO handling uses target pattern allowlists and notes that binutils support is not checked at this top level.
- The chunk ends while processing `--enable-host-pie`, leaving `host_pie`/`gcc_host_pie` final semantics unresolved in this report.

## Unresolved Cross-Chunk References

- `enable_languages` is read and modified here for unsupported-language filtering and COBOL/C++ coupling, but its main parsing and final language selection continue after this chunk.
- `host_makefile_frag` selection begins in this chunk, but the final fragment handling and substitutions continue later.
- `noconfigdirs`, `skipdirs`, `configdirs`, `target_configdirs`, and `build_configdirs` are heavily populated here but are not finalized or applied to recursive configuration until later chunks.
- `enable_host_pie` starts at lines 9795-9804 and continues beyond the requested range.
- Registered options for host shared libraries, libgdiagnostics, stage1 languages, Objective-C/Algol68 GC, target Boehm GC, GCC version path policy, build sysroot, debug prefix maps, build config fragments, vtable verification, serial configure, build-time target tools, maintainer mode, stage1 checking, and `-Werror` are only listed/helped in this chunk; their implementations are outside this range.
- Target tool discovery for `*_FOR_TARGET` variables is declared in substitutions and precious vars here but mostly occurs later.
- Final output generation (`config.status`, Makefile creation, cache writeback, recursive configure invocation) is outside this chunk.
