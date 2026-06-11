# Research: sources/binutils-gdb/gprofng/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gprofng/configure`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/configure/chunk-5590e7c217f2-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/configure/chunk-5590e7c217f2-00002-of-00003_research.md` |
| 3 | 524288-623943 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/configure/chunk-5590e7c217f2-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5590e7c217f2-00001-of-00003`

## `sources/binutils-gdb/gprofng/configure` (partial chunk 1/3)

**Purpose**
This is a generated GNU Autoconf 2.69 `configure` script for `gprofng 2.46.50`. In this chunk it bootstraps a portable shell environment, parses standard and project-specific configure options, canonicalizes `build/host/target`, creates `config.log`/`confdefs.h`, and performs the first large wave of toolchain and libtool capability probes.

**Important symbols and configuration**
- Package identity: `PACKAGE_NAME/TARNAME/VERSION/STRING` are set to `gprofng` / `2.46.50`.
- User-facing options are declared in `ac_user_opts`, notably:
  - `--enable-werror-always`
  - `--disable-gprofng-tools`
  - `--enable-gprofng-debug`
  - `--with-jdk`
  - `--with-system-zlib`
- Output substitution surface is large (`ac_subst_vars`), including build toggles and tool vars such as `BUILD_SRC_*`, `BUILD_COLLECTOR_*`, `BUILD_DOC_*`, `GPROFNG_CFLAGS`, `GPROFNG_LIBADD`, `PTHREAD_*`, `JAVA/JAVAC`, `zlibinc/zlibdir`, `LLVM_CONFIG`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `OBJDUMP`, `LD`, `AR`, `RANLIB`, `LIBTOOL`.
- Core helper functions are autoconf/m4sh-generated:
  - shell/runtime: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`
  - compile/link/header probes: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_*`, `ac_fn_c_check_func`, `ac_fn_c_check_decl`, and C++ equivalents
- Platform triplets are normalized through `config.guess` and `config.sub`, then split into `*_cpu`, `*_vendor`, `*_os`.
- Feature-test macros written into `confdefs.h` here include `STDC_HEADERS`, `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, and optionally `__EXTENSIONS__` / Minix defines.

**Dependencies visible in this chunk**
- Required aux scripts/files: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, `ltmain.sh`.
- External programs heavily probed: `sh`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `rm`, `mkdir`, `ln`, `file`, `hostname`, `uname`.
- Toolchain/binary tooling: `CC`, `CPP`, `CXX`, `LD`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `STRIP`, `BISON`, and on Darwin `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`.
- LLVM/LTO integration is explicitly probed via `LLVM_CONFIG`, `LLVMgold.so`, and `ar --plugin ...`.

**Integration role**
- This script is the build-system entry point for the `gprofng` subproject inside the larger binutils-gdb tree.
- It prepares the substitution variables consumed later by generated `Makefile`s and likely `config.status` output stages not shown in this chunk.
- `ac_subdirs_all='libcollector'` shows it coordinates at least one subcomponent from this level.
- The libtool section means it also determines static/shared archive behavior, symbol extraction rules, linker flavor, and dependency-library policy needed for producing binaries/libraries portably.

**Risks and maintenance concerns**
- This is generated code; direct edits are fragile and should normally be made in `configure.ac`/Automake inputs instead.
- Behavior depends strongly on environment and cache state (`config.site`, `config.cache`, precious vars like `CC`, `CFLAGS`, `CPPFLAGS`); stale cache is treated as a build hazard.
- The script rejects unsafe `srcdir`/working-directory values and warns about whitespace-sensitive libtool paths, so path naming can break builds.
- Tool fallback logic is permissive in cross environments: it may accept unprefixed tools with warnings, which can hide wrong-toolchain selection.
- LTO plugin detection mutates archive commands and performs trial `ar` invocations; that is useful but can be brittle across non-GNU `ar` variants.
- The chunk ends in the middle of a Darwin `-single_module` probe, so platform-specific shared-library handling is incomplete in this view.

**Study notes**
- The repeated compiler probes (`CC`, `CFLAGS`, `-c -o`, dependency mode) are normal: Autoconf, Automake, and Libtool each layer their own checks.
- If researching build toggles, trace `ac_user_opts` names to later `BUILD_*_TRUE/FALSE` substitutions in subsequent chunks; this chunk mostly declares and initializes the option plumbing.
- If researching binary-tooling behavior, the highest-signal areas in this chunk are:
  - linker discovery: `LD`, `with_gnu_ld`
  - archive tooling: `AR`, `RANLIB`, `AR_FLAGS`, plugin handling
  - symbol parsing: `lt_cv_sys_global_symbol_pipe`
  - dependent-library policy: `lt_cv_deplibs_check_method`
- The visible header and compiler probes are generic portability setup, not yet gprofng-specific feature logic.

### Chunk 2: `chunk-5590e7c217f2-00002-of-00003`

## `sources/binutils-gdb/gprofng/configure`

Purpose: this chunk is the generated Autoconf/libtool logic that decides how `gprofng` and its libraries should be compiled, linked, installed, and feature-gated on the current host. It is heavily platform-dispatch code, with separate C and C++ paths, plus gprofng-specific toggles near the end.

Important symbols/configuration:
- Libtool/platform cache vars: `lt_cv_*`, `lt_prog_compiler_*`, `archive_cmds*`, `archive_expsym_cmds*`, `library_names_spec`, `soname_spec`, `dynamic_linker`, `hardcode_action*`, `enable_shared`, `enable_static`, `enable_fast_install`, `objdir`, `LT_OBJDIR`.
- Darwin-specific probes: `lt_cv_apple_cc_single_mod`, `lt_cv_ld_exported_symbols_list`, `lt_cv_ld_force_load`, `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, `_lt_dsymutil`.
- `dlopen` capability detection: `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `lt_cv_dlopen`, `lt_cv_dlopen_libs`.
- Endianness: `ac_cv_c_bigendian`, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`.
- gprofng-specific flags: `GPROFNG_LIBADD`, `gprofng_cflags`, `nolto_cflags`, `GPROFNG_NO_SWITCH_CFLAGS`, `gprofng_cppflags="-U_ASM"`.
- Build gating: `build_src`, `build_collector`, `BUILD_SRC_TRUE/FALSE`, `BUILD_COLLECTOR_TRUE/FALSE`, `subdirs="$subdirs libcollector"`.
- Threading: `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`, `HAVE_PTHREAD`, `HAVE_PTHREAD_PRIO_INHERIT`.
- Java profiling: `enable_gprofng_jp`, `jdk_inc`, `GPROFNG_JAVA_PROFILING`, `GPROFNG_BROKEN_JAVAC`.

Dependencies visible in chunk:
- Toolchain/binary tools: `CC`, `CXX`, `LD`, `AR`, `NM`, `RANLIB`, `OBJDUMP`, `STRIP`, `DSYMUTIL`, `file`, `dump`, `readlink`, `javac`, `java`.
- Shell/text utilities: `grep`, `egrep`, `sed`, `awk`, `tr`, `sort`, `uniq`, `diff`.
- Headers/APIs: `dlfcn.h`, `pthread.h`, `jni.h`, `sys/param.h`, `limits.h`.
- Host/linker semantics are central; many branches depend on `host_os`, `host_cpu`, `with_gnu_ld`, and compiler identity (`GCC`, `GXX`, Clang detection).

Integration role:
- Establishes libtool’s shared/static library recipes for both C and C++, including symbol export handling, runpath/rpath policy, dynamic linker naming, and whether shared libraries are even supported.
- Drives gprofng feature surface: Linux-only `build_collector/build_src` defaults for specific architectures, `libiberty` link mode selection, warning policy, pthread enablement, and optional Java profiling support.
- Produces configure-time substitutions/conditionals that later Makefiles use (`BUILD_*`, `GPROFNG_LIBADD`, `PTHREAD_*`, generated `libtool`).

Risks:
- This is generated script logic; direct edits here are brittle and likely overwritten by regeneration.
- Platform matrix is large and branchy; small changes can regress rare hosts/linkers without obvious coverage.
- Many probes are compile/link/run tests; cross-compiling paths fall back to heuristics, especially for endianness and `dlopen`, which can mis-detect.
- Shared-library behavior depends on linker warning text parsing and command output shape; nonstandard toolchain wrappers can break detection.
- Java detection is Linux-path-biased in this chunk (`include/linux`), so portability depends on unseen branches or caller overrides like `--with-jdk`.

Study notes:
- The repeated C/C++ sections are libtool tag expansions, not independent handwritten implementations.
- The most gprofng-specific logic in this chunk starts after endianness: `GPROFNG_LIBADD`, warning/LTO flags, architecture allowlist for collector/source builds, pthread setup, and JDK discovery.
- If behavior seems wrong in builds, the high-value debug variables from this chunk are `enable_shared`, `can_build_shared`, `build_collector`, `build_src`, `PTHREAD_*`, `enable_gprofng_jp`, and the relevant `lt_cv_*` cache results.

### Chunk 3: `chunk-5590e7c217f2-00003-of-00003`

## `sources/binutils-gdb/gprofng/configure`

Partial-view note: this chunk is the late-stage `configure` logic for `gprofng`, including feature probes, substitution variable finalization, `config.status` generation, and embedded `libtool` emission.

**Purpose**
This section converts probe results into concrete build outputs: `confdefs.h`/`config.h`, `Makefile` substitutions, `libtool`, dependency stubs, and recursive sub-configure invocations. It is the handoff from environment detection to build-system materialization.

**Important symbols / configuration**
- `GPROFNG_BROKEN_JAVAC`: set by compiling a tiny Java file; gates Java usability.
- `enable_gprofng_debug` -> `#define DEBUG 1`: explicit `--enable-gprofng-debug=yes|no`.
- libc probe emits `LIBC=...`; if detected as musl, writes `#define __MUSL_LIBC 1`.
- `bfd_cv_ld_as_needed`, `no_as_needed`, `LD_NO_AS_NEEDED`: linker capability probe for `--as-needed`/`--no-as-needed`.
- `EXPECT` and `ac_cv_libctf_tcl_try`: uses `expect` to check whether Tcl has `try`; drives `TCL_TRY_TRUE/FALSE`.
- `zlibdir`, `zlibinc`, `--with-system-zlib`: defaults to in-tree zlib, cleared for system zlib.
- `build_doc`, `MAKEINFO`: enables info docs only when `makeinfo` exists and is GNU texinfo `>= 6.5`.
- `BASH`: discovered and substituted as a tool dependency.
- `GPROFNG_CFLAGS`, `GPROFNG_CPPFLAGS`, `NOLTO_CFLAGS`: exported into generated makefiles.
- Feature defines: `HAVE_DECL_BASENAME`, `HAVE_CLOCK_GETTIME`, `HAVE_ASM_HWPROBE_H`; `CLOCK_GETTIME_LINK=-lrt` when needed.

**Dependencies visible here**
- Toolchain/utilities: `CC`, `LD`, `grep`, `sed`, `awk`, `expect`, `makeinfo`, `bash`, `mktemp`, `diff`.
- Templates/outputs: `Makefile`, `src/Makefile`, `gp-display-html/Makefile`, `doc/Makefile`, `common/config.h.in`.
- Libtool input: `$ac_aux_dir/ltmain.sh`.
- Runtime/system deps: optional `librt` for `clock_gettime`, optional in-tree vs system `zlib`.

**Integration role**
- Populates `confdefs.h` and later generates `config.h`.
- Instantiates makefiles with discovered tool paths/flags.
- Generates `config.status`, which can re-run substitutions without repeating all probes.
- Emits a full project-local `libtool` script, including a `CXX` tag configuration.
- Recurses into subdirectories using sanitized `ac_sub_configure_args`.

**Risks / gotchas**
- This is generated Autoconf output; manual edits here are usually not the source of truth.
- musl detection is heuristic (`__DEFINED_va_list`) and could misclassify unusual libc/header environments.
- `--as-needed` detection only checks `ld --help`; support may differ from actual compiler-driver behavior.
- Tcl `try` support is only enabled for native builds with `build_src`, `build_collector`, and `host == target`; cross/native behavior differs materially.
- `clock_gettime` probing is split between plain libc and `-lrt`; platform behavior may still vary.
- `build_man` stays `false` in this visible chunk; only `build_doc` is conditionally enabled here.
- `config.status`/`libtool` generation has heavy quoting/substitution logic; shell portability bugs are a likely failure mode.

**Study notes**
- Separate “probe variables” (`ac_cv_*`, `bfd_cv_*`) from emitted build variables (`LD_NO_AS_NEEDED`, `CLOCK_GETTIME_LINK`, `BUILD_DOC_*`).
- The large second half is mostly generated infrastructure: `config.status` creation, substitution AWK scripts, header instantiation, depfile bootstrapping, and libtool assembly.
- For ABI/build-tooling study, the most consequential outputs in this chunk are `config.h`, `libtool`, linker flags, and the `CXX` libtool tag configuration.
