# Chunk Research: chunk_a45f1e90cadd_0003

Source path: `sources/gcc/libsanitizer/configure`
Line range: 17383-20812

## Scope

This chunk is the final slice of the generated GNU Autoconf 2.69 `configure` script for GCC's `libsanitizer` subtree. It starts in the tail of RPC/XDR header probing, finishes the libsanitizer-specific configuration decisions, then emits and optionally runs `config.status`. The range ends at physical EOF, so all remaining output generation for `Makefile`, `config.h`, `libtool`, `gstdint.h`, sanitizer subdirectory makefiles, and final warnings is visible here.

Because this is generated shell, most "APIs" are script entry points, command-line options, generated files, cache variables, and `config.status` tags rather than C functions.

## APIs And Outputs

- Public configure options handled in this range:
  - `--enable-werror` controls whether `-Werror` is appended to `WARN_FLAGS` unless explicitly set to `no`.
  - `--with-gcc-major-version-only=yes` switches `get_gcc_base_ver` from `cat` to a `sed` command that extracts only the leading major version.
  - `--enable-cet=yes|no|auto` controls Intel CET probing and flag injection.
- Header/config defines completed in this chunk:
  - `HAVE_RPC_XDR_H` and `HAVE_TIRPC_RPC_XDR_H` are added to `confdefs.h` when the corresponding headers were detected.
  - `RPC_DEFS` is derived as preprocessor flags with explicit `=1` or `=0` values for both RPC header probes.
- Automake/libsanitizer conditionals finalized or checked:
  - `LIBBACKTRACE_SUPPORTED_TRUE/FALSE` is set only when `BACKTRACE_SUPPORTED=1` and `BACKTRACE_USES_MALLOC=0`.
  - Required conditionals are validated before `config.status` creation: `AMDEP`, `am__fastdepCC`, `MAINTAINER_MODE`, `am__fastdepCXX`, `am__fastdepCCAS`, `ENABLE_DARWIN_AT_RPATH`, `TSAN_SUPPORTED`, `LSAN_SUPPORTED`, `HWASAN_SUPPORTED`, `USING_MAC_INTERPOSE`, `SANITIZER_SUPPORTED`, and `LIBBACKTRACE_SUPPORTED`.
- Configured files registered:
  - Always: `Makefile`, `libsanitizer.spec`, `libbacktrace/backtrace-supported.h`, `config.h`, `interception/Makefile`, `sanitizer_common/Makefile`, `libbacktrace/Makefile`, `lsan/Makefile`, `asan/Makefile`, and `ubsan/Makefile`.
  - Conditional: `tsan/Makefile` when `TSAN_SUPPORTED=yes`, and `hwasan/Makefile` when `HWASAN_SUPPORTED=yes`.
- `config.status` supports the tags `default-1`, `depfiles`, `libtool`, `gstdint.h`, all registered files above, and `config.h`.
- Generated side outputs at runtime include `confcache`, `config.status`, `config.log` appends, generated makefiles, `config.h`, `libtool`, `gstdint.h`, dependency stub files under Automake `$(DEPDIR)`, `stamp-hN`, and temporary files/directories such as `confXXXXXX`, `tmp-stdint.h`, `vpsed$$`, and `tmp$$`.

## Control Flow

- The chunk begins by finishing header checks. It appends `rpc_defs` based on cached `ac_cv_header_rpc_xdr_h` and a new `ac_cv_header_tirpc_rpc_xdr_h` probe, then assigns `RPC_DEFS`.
- It registers output files and parses late options, then probes warning options by temporarily replacing `CFLAGS` with each tested warning flag and compiling an empty C program through `ac_fn_c_try_compile`. Supported flags are accumulated in `WARN_FLAGS`; `CFLAGS` is restored afterward.
- CET flow is host-sensitive:
  - On Linux x86 and x86_64 with `--enable-cet=auto`, the script compiles with `-fcf-protection`, rejects targets without `__SSE2__`, and requires assembler acceptance of `asm ("setssbsy")`.
  - With `--enable-cet=yes`, assembler support for `setssbsy` is mandatory and failure aborts configure.
  - Other hosts force `enable_cet=no`.
  - Successful CET detection sets `CET_FLAGS="-fcf-protection -mshstk"`.
- For MIPS hosts, `FILE64_FLAGS="-D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64"` is added to keep sanitizer `stat` layout synchronized with LLVM. Non-MIPS hosts get no file-offset flags here.
- The script updates the configure cache, normalizes `prefix` and `exec_prefix`, converts `LIBOBJS` into `LIBOBJS`/`LTLIBOBJS` object lists, and validates Automake conditionals.
- `config.status` is emitted as an executable shell script. It contains its own M4sh prologue, option parser, `--recheck` path, substitution machinery, config header machinery, and tag dispatch.
- If `no_create` is not `yes`, configure temporarily redirects fd 5 away from `config.log`, executes `$SHELL $CONFIG_STATUS` with `--quiet` when requested, restores logging, and exits nonzero if `config.status` failed.
- At the very end, unrecognized configure options are warned about when option checking is enabled.

## State And Data Effects

- The chunk mutates build configuration state through shell variables: `rpc_defs`, `RPC_DEFS`, `LIBBACKTRACE_SUPPORTED_TRUE/FALSE`, `ac_config_files`, `ac_config_headers`, `WARN_FLAGS`, `get_gcc_base_ver`, `enable_cet`, `CET_FLAGS`, `FILE64_FLAGS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, `EXTRA_ASFLAGS`, `LIBOBJS`, and `LTLIBOBJS`.
- It writes feature definitions into `confdefs.h`, then embeds those definitions into `config.status` so `config.h` can be generated from `config.h.in`.
- It writes cache state only if the selected `cache_file` is writable and differs from the new `confcache`; `/dev/null` is deliberately not updated.
- `config.status` creates a private temporary directory and installs cleanup traps unless `--debug` was requested.
- `CONFIG_FILES` generation substitutes `@...@` variables through generated AWK scripts, applies `VPATH` neutralization when `srcdir=.`, handles old templates that reference dataroot-derived variables, and atomically replaces generated files via temporary output.
- `CONFIG_HEADERS` generation uses an AWK script derived from `confdefs.h`, preserves existing `config.h` if unchanged, and writes Automake stamp files.
- The `depfiles` command scans generated Makefiles for Automake dependency includes and creates missing dependency files containing `# dummy`.
- The `libtool` command writes the configured libtool script, imports pieces from `$ac_aux_dir/ltmain.sh`, selects optimized shell helper implementations when available, appends C and CXX tag configurations, and marks the result executable.
- The `gstdint.h` command writes a generated fallback integer-types header from cached type/header probes and replaces the existing file only when contents differ.
- Sanitizer subdirectory Makefile post-processing removes a VPATH helper expression, appends `MULTISUBDIR =`, then sources `${multi_basedir}/config-ml.in` with `ml_norecursion=yes`.

## Dependencies

- Autoconf/M4sh helpers and variables defined earlier are required: `as_fn_error`, `as_fn_append`, `as_fn_mkdir_p`, `as_fn_exit`, `ac_fn_c_try_compile`, `ac_fn_c_check_header_mongrel`, `as_echo`, `as_tr_sh`, `as_dirname`, `as_expr`, `ac_includes_default`, and many logging/status variables.
- Compiler and toolchain dependencies include `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, assembler support for CET instructions, `$CC --version` for `gstdint.h`, and basic POSIX tools such as `sed`, `awk`, `grep`, `sort`, `diff`, `mv`, `cmp`, `chmod`, `mktemp`, `mkdir`, and `expr`.
- Build-system inputs include Makefile/config templates, `config.h.in`, `${multi_basedir}/config-ml.in`, `$ac_aux_dir/ltmain.sh`, Automake-generated Makefile content, and prior libtool probe results.
- Cached probe variables from earlier chunks drive generated output: `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, `TSAN_SUPPORTED`, `HWASAN_SUPPORTED`, `acx_cv_header_stdint`, `acx_cv_type_int*_t`, `ac_cv_type_*`, `ac_cv_sizeof_void_p`, libtool `lt_*` variables, and all substitution names in `ac_subst_vars`.
- Host/build identity variables from earlier canonicalization drive CET, file-offset, libtool, and path behavior: `host`, `host_os`, `build`, `target`, `srcdir`, `ac_pwd`, `with_multisubdir`, `with_multisrctop`, `with_target_subdir`, and `multi_basedir`.

## Risks And Invariants

- This range is generated code; manual edits are fragile because quoting layers alternate between configure-time shell, generated `config.status` shell, generated AWK, generated sed scripts, and generated libtool shell.
- `--enable-cet=yes` is intentionally hard-failing on x86 Linux if the assembler cannot compile `setssbsy`. `auto` silently disables CET on failure, so behavior differs sharply by option value.
- CET auto-detection requires `__SSE2__` in the compile test. On unusual x86 configurations this can disable CET even if parts of the assembler/toolchain know the instruction.
- `EXTRA_ASFLAGS=$CET_FLAGS` overwrites rather than appends to any prior `EXTRA_ASFLAGS` value visible at this point. This appears deliberate in the generated script but is an integration risk if earlier chunks expect preexisting assembler flags to survive.
- `FILE64_FLAGS` is MIPS-only in this chunk despite the comment saying the flags are always set to sync with LLVM; cross-chunk or source macro history is needed to explain that discrepancy.
- `WARN_FLAGS` support checks compile with only the candidate option in `CFLAGS`, not the user's full saved `CFLAGS`. That isolates warning-flag acceptance but may miss interactions with user-required compiler modes.
- `RPC_DEFS` always records both header tests as explicit 0/1 flags; downstream code must tolerate systems where neither RPC header is present.
- `gstdint.h` generation depends on earlier type probes being internally consistent. For example, missing or malformed `acx_cv_type_intptr_t` would produce invalid `typedef u$acx_cv_type_intptr_t uintptr_t;`.
- The Makefile post-processing cases use unquoted `$ac_file`, `vpsed$$`, and `tmp$$`; paths with shell metacharacters or whitespace would be unsafe. Autoconf generally assumes sane generated file names here.
- Sourcing `${multi_basedir}/config-ml.in` is a control-flow dependency with side effects on generated Makefiles. Missing or incompatible multilib support scripts abort or corrupt per-directory generation.
- `config.status` executes generated commands from prior probe variables, especially libtool command fragments. Correct quoting of `sed_quote_subst`, `double_quote_subst`, and delayed substitutions is critical.
- Running with `--debug` disables normal temporary directory cleanup, leaving generated intermediates in the build directory.

## Unresolved Cross-Chunk References

- The first `rpc/xdr.h` probe begins before line 17383; this chunk only shows its successful define emission and `rpc_defs` mapping.
- The origin and intended consumers of `RPC_DEFS`, `WARN_FLAGS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, `EXTRA_ASFLAGS`, and `get_gcc_base_ver` are outside this line range in templates or Makefile fragments.
- The definitions and prior assignments for all validated Automake conditionals are earlier in `configure`; this chunk only checks that they exist.
- The full libtool probe logic that produces the numerous `lt_*`, `archive_*`, `hardcode_*`, and CXX tag variables is before this chunk.
- The `gstdint.h` decision tree depends on integer type probes around the earlier `checking what to include in gstdint.h` section and on consumers of the generated header elsewhere.
- The semantics of `${multi_basedir}/config-ml.in` are external to this file; this chunk only shows where it is sourced.
- The templates for `Makefile`, `libsanitizer.spec`, `libbacktrace/backtrace-supported.h`, subdirectory Makefiles, and `config.h.in` are not visible here, so the exact substitutions consumed from this chunk must be verified against those files.
- Tests that validate generated configure output, CET flag behavior, RPC header macro propagation, multilib makefile rewriting, and sanitizer subdirectory selection are outside this chunk.
