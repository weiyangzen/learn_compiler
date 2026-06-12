# Chunk Research: chunk_b3bab70c2b4b_0001

Source path: `sources/gcc/libphobos/configure`
Line range: 1-9203

## Scope Summary

This chunk is the generated Autoconf/Automake/Libtool front half of `libphobos/configure`. It initializes portable shell behavior, parses user-facing configure options, validates source/build directories and cache state, discovers C and D compilers, checks common C headers and build tools, handles selected libphobos-specific setup such as GDC compilation and CET flags, then enters the default C libtool configuration. The chunk ends mid-libtool compiler capability probing at line 9203, before the full libtool script and later libphobos/druntime platform feature checks are complete.

## Exposed Configure API

The command-line API visible in this chunk includes standard Autoconf installation and system-type options plus libphobos-specific toggles:

- `--enable-multilib`, defaulting to `yes`, controls multi-variant runtime builds.
- `--enable-cet={yes,no,auto}`, defaulting to `auto`, probes Intel CET support for x86 Linux targets.
- `--enable-shared[=PKGS]`, `--enable-static[=PKGS]`, `--with-pic`, `--enable-fast-install`, and `--disable-libtool-lock` feed libtool state.
- `--enable-maintainer-mode`, `--enable-silent-rules`, and `--enable-werror` are advertised; only maintainer and silent rules are acted on in this chunk.
- `--enable-libphobos`, `--with-libphobos-druntime-only={yes,no,auto}`, and `--enable-libphobos-checking[=LIST]` are advertised and registered, but their decisive logic appears after this chunk.
- `--without-libatomic`, `--without-libbacktrace`, `--with-target-system-zlib={yes,no,auto}`, `--with-cross-host=HOST`, `--with-gcc-major-version-only`, `--enable-version-specific-runtime-libs`, and `--with-toolexeclibdir=DIR` are accepted but mostly unresolved in this chunk.

Influential environment variables declared here include `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GDC`, `GDCFLAGS`, `CCAS`, and `CCASFLAGS`. The script records these as precious variables where applicable and rejects cache reuse if their values change incompatibly.

The generated helper API in this chunk includes:

- Shell helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- C test helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, and `ac_fn_c_check_member`.
- D test helpers: `ac_fn_d_try_compile` and `ac_fn_d_try_link`.

## Control Flow

Lines 1-564 perform M4sh initialization. The script normalizes shell behavior, probes usable echo/printf behavior, sets locale to `C`, disables problematic environment variables, locates its own path, and may re-exec under a better shell through `CONFIG_SHELL`. It then defines portable helper functions and fallback implementations for directory creation, executable checks, appending, arithmetic, and error exits.

Lines 570-1399 establish package identity and parse arguments. `PACKAGE_TARNAME` is `libphobos`, while `PACKAGE_NAME` and `PACKAGE_VERSION` are placeholders. The source tree is identified by `libdruntime/gcc/attribute.d`. Option parsing maps `--enable-*` and `--with-*` names to shell variables, warns or errors for unrecognized options depending on `--enable-option-checking`, validates absolute installation directories, infers preliminary cross-compilation state from `--build`/`--host`, resolves `srcdir`, and captures precious variable values for cache consistency.

Lines 1400-1621 print `--help`/`--version` output and optionally recurse into subdirectory help. This is where the user-visible libphobos options and `GDC`/`GDCFLAGS` environment variables are documented.

Lines 1623-2455 define compiler-test helpers, create `config.log`, install cleanup traps, initialize `confdefs.h`, load `config.site` files and caches, and reject cache reuse if precious environment variables changed. This section is generic Autoconf control scaffolding.

Lines 2456-2649 start the main body. The script selects `config.h` as a generated header, parses `--enable-multilib`, computes `multi_basedir`, marks multilib builds with subdirectories as possibly cross-compiling, finds auxiliary scripts (`install-sh`, `config.guess`, `config.sub`), canonicalizes build/host/target triplets, and applies a target-derived program prefix if appropriate.

Lines 2654-3965 perform C compiler, preprocessor, and base header setup. The script searches for prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, verifies that the C compiler links executables, computes `EXEEXT` and `OBJEXT`, detects GNU C, selects default `CFLAGS`, probes ISO C89 flags, checks `-c -o` support, discovers `CPP`, finds robust `grep` and `egrep`, checks ANSI and common headers, and defines portability macros such as `STDC_HEADERS`, `HAVE_*`, `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, and `__EXTENSIONS__`.

Lines 3965-4545 run Automake initialization. The script fixes `target_alias`, sets Automake API version `1.15`, discovers install tooling, validates build-environment sanity including timestamp behavior, constructs `program_transform_name`, locates the `missing` helper, sets `install_sh`, finds `strip` for cross builds, locates a thread-safe `mkdir -p`, finds `awk`, checks `MAKE`, configures silent-rule variables, rejects already-configured source directories, and sets `CYGPATH_W`.

Lines 4455-5430 include a repeated C compiler setup followed by D compiler setup. `CCAS` defaults to `CC` and `CCASFLAGS` to `CFLAGS`. The C compiler discovery/check sequence is repeated in generated form. Then the script switches to `ac_ext=d`, searches for prefixed and unprefixed `gdc`, records `GDC --version`, computes an absolute libphobos source directory, temporarily adds `-fno-druntime -nostdinc -I $phobos_cv_abs_srcdir/libdruntime` to `GDCFLAGS`, and compiles a minimal D source `module object; extern(C) int main() { return 0; }`. Failure to compile D sources is fatal.

Lines 5434-5684 handle maintainer mode, `ranlib`, `MAKE`, and CET. `--enable-maintainer-mode` sets `MAINTAINER_MODE_TRUE/FALSE` and `MAINT`. `RANLIB` is discovered. `--enable-cet` accepts only `yes`, `no`, or `auto`. For `i[34567]86-*-linux*` and `x86_64-*-linux*`, auto mode compiles with `-fcf-protection` and checks `__SSE2__` plus `asm ("setssbsy")`; explicit `yes` requires assembler support. Successful CET sets `CET_FLAGS="-fcf-protection -mshstk"` and `DCFG_ENABLE_CET=true`; otherwise `DCFG_ENABLE_CET=false`. `AR` defaults to `ar` if unset and `CC_FOR_BUILD` defaults to `gcc`.

Lines 5688-9203 begin Libtool 2.2.7a setup. The script warns on whitespace in `pwd`, defines libtool quoting substitutions, finds robust `sed`, `fgrep`, `ld`, `nm` or `dumpbin`, symlink support, maximum command-line length, shell features, `objdump`, platform-specific dependent-library recognition, clang/LLVM gold plugin support, `ar`/`strip`/`ranlib` with optional LTO plugin flags, old archive commands, symbol extraction pipelines from `nm`, libtool lock policy, platform linker/ABI fixes, Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`) and Darwin linker flags, `dlfcn.h`, shared/static/PIC/fast-install options, libtool output path, object directory, and initial C tag variables. The chunk ends while checking whether the C compiler supports `-fno-rtti -fno-exceptions`.

## State and Outputs

Major state initialized or mutated in this chunk:

- Package identity: `PACKAGE='libphobos'`, `VERSION='version-unused'`, `ac_unique_file='libdruntime/gcc/attribute.d'`.
- Build triples: `build`, `host`, `target` plus CPU/vendor/OS components; `cross_compiling` can be `no`, `yes`, or `maybe`.
- Installation and Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `CYGPATH_W`, `MAINTAINER_MODE_TRUE/FALSE`.
- C toolchain state: `CC`, `CFLAGS`, `CPP`, `GCC`, `EXEEXT`, `OBJEXT`, `CPPFLAGS`, `ac_cv_*` cache variables, and `confdefs.h` macros.
- D toolchain state: `GDC`, `GDCFLAGS`, D compile/link command templates, and `phobos_cv_abs_srcdir`.
- CET state: `enable_cet`, `CET_FLAGS`, and `DCFG_ENABLE_CET`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `LD`, `NM`, `DUMPBIN`, `LN_S`, `max_cmd_len`, `OBJDUMP`, `deplibs_check_method`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, `old_archive_cmds`, `lock_old_archive_extraction`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, and many `lt_cv_*` cache values.

Files created or modified at configure runtime include `config.log`, `confdefs.h`, temporary `conftest*` files, possible `.libs`/`_libs` probes, and later generated outputs through `config.status`. This chunk registers `config.h` via `ac_config_headers` and `default-1` via `ac_config_commands`, but actual output generation occurs after this chunk.

## Dependencies

Runtime dependencies visible here include a POSIX-ish shell, `sed`, `expr`, `grep`, `egrep`, `fgrep`, `sort`, `uniq`, `diff`, `mkdir`, `rm`, `ls`, `install` or `install-sh`, `config.guess`, `config.sub`, a working C compiler/preprocessor/linker, a working GDC compiler, `make`, `awk`, and archiving/binutils tools such as `ar`, `ranlib`, `strip`, `nm`, `ld`, and `objdump`. Darwin-specific paths require `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64` where applicable. Clang/LTO support may use `llvm-config`, `LLVMgold.so`, or GCC LTO plugin files.

Source-tree dependencies include `libdruntime/gcc/attribute.d` for source validation and `$phobos_cv_abs_srcdir/libdruntime` for the D compiler probe include path. The script also depends on `$ac_aux_dir/ltmain.sh` for libtool generation.

## Risks and Edge Cases

- The file is generated, so direct edits to this shell script risk being overwritten by Autoconf/Automake/Libtool regeneration.
- The source path and working directory checks reject spaces or shell metacharacters in several places. Libtool explicitly warns that whitespace in `pwd` is poorly supported.
- Cache reuse is intentionally brittle for precious variables; changing `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, or triplet aliases can force a fatal “environment can compromise the build” error.
- Cross-compilation uses prefixed tools when possible but falls back to unprefixed tools with warnings; a misconfigured `PATH` can silently select host tools until later failures.
- The D compiler probe is fatal and requires `GDC` to compile with `-fno-druntime -nostdinc -I <src>/libdruntime`. This can fail even if `gdc` exists but is not the matching in-tree compiler.
- A visible generated fallback assignment for prefixed GDC search uses `"$ac_tool_prefix}gdc"` with an unmatched brace. Earlier prefixed GDC discovery normally runs first, but if that later fallback is reached it could form an invalid command name.
- CET auto-detection is limited to x86 Linux host patterns and requires SSE2/multi-byte NOP support plus `setssbsy` assembler support. Explicit `--enable-cet=yes` is fatal if the assembler lacks CET support.
- The libtool dependent-library recognition table is platform-specific and can degrade to `unknown`; file-magic warnings indicate libtool may misclassify shared libraries.
- This chunk ends while libtool’s C compiler capability detection is incomplete, so variables such as PIC flags, shared-library link commands, and final libtool tag details are not fully determined here.

## Unresolved Cross-Chunk References

- `ac_subst_vars` lists many libphobos/druntime outputs not assigned in this chunk, including CPU/OS conditionals, `OS_DFLAGS`, `OS_LINK_SPEC`, `DCFG_THREAD_MODEL`, qsort/atomic/libatomic/libbacktrace/zlib support, libphobos enablement flags, checking flags, install directories, and warning flags. Their logic must appear later.
- `ac_subst_files` contains `DRTSTUFF_SPEC`, but this chunk does not determine its final substitution.
- `--enable-libphobos`, `--with-libphobos-druntime-only`, `--enable-libphobos-checking`, `--with-libatomic`, `--with-libbacktrace`, `--with-target-system-zlib`, `--with-toolexeclibdir`, and version-specific runtime options are accepted and advertised here but not resolved in this line range.
- `ac_config_commands="$ac_config_commands default-1"` is registered, but the corresponding command body and final `config.status` generation are outside this chunk.
- Libtool setup continues past line 9203. The final `libtool` script content, C tag variables, D tag variables, shared-library commands, PIC flags, and platform-specific link rules are cross-chunk dependencies.
- The generated output templates (`Makefile`, `libdruntime/Makefile`, `src/Makefile`, `testsuite/Makefile`, and `config.h` finalization, inferred from libphobos configure conventions) are not emitted in this chunk and require later lines for authoritative mapping.
