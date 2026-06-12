# Chunk Research: chunk_646337bdb44a_0003

Source path: `sources/gcc/libitm/configure`
Line range: 17288-21671

## Scope Summary

This chunk covers the late feature-detection and output-generation phase of the generated `libitm` Autoconf script. It starts at the end of the TLS probe, then checks compiler/linker visibility features, discovers the linker, computes linker flags, selects symbol-versioning support, detects target assembler and atomic capabilities, applies target-specific configuration from `configure.tgt`, emits configure cache data, validates Automake conditionals, and writes the generated `config.status` script.

The final third of the chunk is generated `config.status` body text. It contains the runtime machinery used after configure completes to instantiate `config.h`, `Makefile`, `testsuite/Makefile`, `libitm.spec`, `libtool`, dependency files, multilib support, and `gstdint.h`.

## APIs And Generated Entry Points

- Feature probes and preprocessor defines:
  - Completes the TLS check and defines `HAVE_TLS` when `--enable-tls` and `gcc_cv_have_tls` are both yes.
  - Checks C attribute support and defines `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, and `HAVE_ATTRIBUTE_ALIAS`.
  - Checks assembler CFI support and defines `HAVE_AS_CFI_PSEUDO_OP`.
  - Determines the C++ ABI mangling code for `size_t` and defines `MANGLE_SIZE_T`.
  - Checks `__sync_val_compare_and_swap` and 64-bit variants, defining `HAVE_SYNC_BUILTINS` and `HAVE_64BIT_SYNC_BUILTINS`.
  - Checks x86 AVX/RTM and PowerPC/s390 HTM assembler support, defining `HAVE_AS_AVX`, `HAVE_AS_RTM`, and `HAVE_AS_HTM`.
  - Checks ELF-style weak reference behavior and defines `HAVE_ELF_STYLE_WEAKREF`.

- Linker and versioning setup:
  - Handles `--with-gnu-ld`, discovers `LD` from `$CC -print-prog-name=ld` or `PATH`, and sets `with_gnu_ld` from `lt_cv_prog_gnu_ld`.
  - Tests `-mclear-hwcap` and sets `HWCAP_LDFLAGS` plus `HAVE_HWCAP_TRUE/FALSE`; clears those flags again when compiling with `__AVX__`.
  - Detects GNU gold, mold, and Wild linkers and converts linker version text to numeric `libitm_gnu_ld_version`.
  - Accepts `--enable-symvers={yes,no,gnu*,sun}`, resolves it to `gnu`, `sun`, or `no`, validates shared libgcc availability, and defines `LIBITM_GNU_SYMBOL_VERSIONING` for GNU-style symbol versions.
  - Sets Automake conditionals `LIBITM_BUILD_VERSIONED_SHLIB_*`.

- Target and build flags:
  - Sources `${srcdir}/configure.tgt`, errors out on `UNSUPPORTED`, and applies target-provided `XCFLAGS`.
  - Processes `--enable-werror` and appends `-Wall`/`-Werror` to `XCFLAGS` when using GCC.
  - Processes `--enable-cet={yes,no,auto}` for Linux x86 hosts, probes `setssbsy` and `-fcf-protection`, and appends `-fcf-protection -mshstk` when CET is enabled.
  - Builds `link_itm` for `libitm.spec` based on `enable_shared`.
  - Sets architecture conditionals `ARCH_ARM`, `ARCH_X86`, `ARCH_X86_AVX`, and `ARCH_FUTEX`.
  - Handles `--with-gcc-major-version-only` by choosing either raw base-version text or major-version extraction.

- Generated `config.status` interfaces:
  - Supports `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, and `--header=FILE[:TEMPLATE]`.
  - Accepts generated targets `config.h`, `Makefile`, `testsuite/Makefile`, `libitm.spec`, and command targets `default-1`, `depfiles`, `libtool`, and `gstdint.h`.
  - Emits shell helpers such as `as_fn_error`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.

## Control Flow

The feature-detection flow is linear but cache-aware. Each probe first checks its `*_cv_*` cache variable, otherwise writes a temporary `conftest`, compiles, links, or runs it through Autoconf helpers such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, and `ac_fn_c_try_run`, then removes temporary files and records a yes/no result. Successful probes append `#define` lines to `confdefs.h`; failed required probes call `as_fn_error`.

The linker path starts from user input and GCC introspection. If GCC reports an absolute linker path, the script canonicalizes it and uses it directly. Otherwise it searches `PATH`, optionally preferring GNU or non-GNU ld according to `--with-gnu-ld`. Once `LD` is fixed, later hardware-capability and symbol-version checks depend on that same linker identity and version.

Symbol versioning is resolved in stages. A user `yes` is only meaningful when shared libraries and an `LD` are available. GNU ld defaults to `gnu`; Solaris 2 defaults to `sun`; unsupported targets become `no`. If symbol versioning remains enabled, the script verifies shared `libgcc_s`, applies minimum GNU ld version checks, allows gold/mold/Wild as GNU-compatible, and otherwise emits warnings before disabling versioning.

Target configuration is intentionally delayed until after size and linker checks. The script sources `configure.tgt`, applies `XCFLAGS`, then performs target-sensitive probes for atomic builtins and assembler instruction support. This ordering lets `configure.tgt` influence compiler flags used by the atomic and assembly tests.

After feature detection, the script writes the cache twice in this chunk: once before warning/CET processing and once before final `config.status` generation. Each cache-write block filters variables containing newlines, serializes `*_cv_*` values, compares against `$cache_file`, and atomically replaces the cache where possible.

The `config.status` generation path writes a new executable shell script, embeds the current configuration and substitution variables, then optionally executes it unless `no_create=yes`. The generated script parses its own options, recreates configure on `--recheck`, creates a private temporary directory, builds AWK scripts for `@VAR@` substitutions and `config.h` defines, instantiates requested files/headers, runs command hooks, and exits through `as_fn_exit`.

## State And Data Flow

- `confdefs.h` accumulates compile-time feature macros used to generate `config.h`.
- `CFLAGS` and `LDFLAGS` are repeatedly saved and restored around probes. Notable temporary values include `-Werror`, `-mclear-hwcap`, `-lgcc_s`, `-march=zEC12`, and CET flags.
- `XCFLAGS` collects target and policy flags for later Makefile substitution: target `XCFLAGS`, optional `-Wall`, optional `-Werror`, `XPCFLAGS`, and optional CET flags.
- `LD`, `with_gnu_ld`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `libitm_ld_is_gold`, `libitm_ld_is_mold`, `libitm_ld_is_wild`, and `libitm_gnu_ld_version` describe linker identity and drive versioned-library decisions.
- `enable_symvers` evolves from user input or default `yes` into one of `gnu`, `sun`, or `no`.
- `HWCAP_LDFLAGS`, `SECTION_LDFLAGS`, and `OPT_LDFLAGS` collect linker flags for generated Makefiles. The visible `--gc-sections` test is effectively unreachable under the condition `with_gnu_ld = notbroken`.
- Automake conditional pairs use the `NAME_TRUE` empty-string / `NAME_FALSE='#'` convention to include or comment out Makefile fragments.
- `ac_config_files` accumulates output templates: `Makefile`, `testsuite/Makefile`, and `libitm.spec`.
- `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, and `CONFIG_COMMANDS` drive final file and command instantiation.
- The generated `gstdint.h` command consumes earlier type-probe variables such as `acx_cv_header_stdint`, `acx_cv_type_int*_t`, `ac_cv_type_uint64_t`, `ac_cv_type_uintptr_t`, and `ac_cv_sizeof_void_p`.

## Dependencies

This chunk depends on Autoconf shell helpers and variables defined earlier in the file: `as_fn_error`, `as_fn_append`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_decl`, `as_echo`, `as_lineno`, `cross_compiling`, `host`, `target`, `target_cpu`, `target_os`, `enable_shared`, `cache_file`, `no_create`, and many substitution variables.

It depends on external build tools and shell commands: `$CC`, `$LD`, `$AWK`, `$SED`, `$GREP`, `$EGREP`, `$FGREP`, `$ECHO`, `tr`, `diff`, `mv`, `cmp`, `chmod`, `mkdir`, `mktemp`, `expr`, and the platform shell. Compiler and linker behavior are tested by compiling small C/C++ snippets.

It depends on GCC/libitm source-tree files outside this chunk: `${srcdir}/configure.tgt`, `${multi_basedir}/config-ml.in`, `ltmain.sh` through `$ltmain`, `config.h.in`, `Makefile.in`, `testsuite/Makefile.in`, and `libitm.spec.in`.

It depends on Libtool state prepared earlier, including `macro_version`, `macro_revision`, `enable_static`, `pic_mode`, `archive_cmds`, C and C++ tag variables, relink variables, hardcode settings, and many `lt_*` quoted variants.

It depends on Automake conditionals set earlier for `GENINSRC`, `AMDEP`, `am__fastdepCC`, `am__fastdepCXX`, `am__fastdepCCAS`, `BUILD_INFO`, `ENABLE_DARWIN_AT_RPATH`, and `MAINTAINER_MODE`; this chunk validates those but does not define them.

## Risks And Edge Cases

- The first line of the chunk is inside the TLS probe cleanup path. The full setup for `enable_tls`, `gcc_cv_have_tls`, pthread flags, and save/restore state is in the previous chunk.
- The hardware-capability test assigns `LDFLAGS="$LFLAGS -mclear-hwcap"`, using `LFLAGS` rather than the saved `LDFLAGS`. This may be inherited generated-code behavior, but locally it looks like a typo or legacy variable dependency.
- The `--gc-sections` test is guarded by `with_gnu_ld = notbroken`, while normal GNU ld detection sets `with_gnu_ld=yes`. As visible here, the test is disabled by construction and the surrounding comments explicitly describe it as broken.
- Linker-version parsing assumes the last field of `$LD --version` is a dotted numeric version after stripping date-like suffixes. Nonstandard linker banners can produce misleading `libitm_gnu_ld_version` values, although gold/mold/Wild get separate compatibility checks.
- Cross-compiling changes probe behavior. For ELF-style weakrefs the script guesses yes for most hosts but no for old Darwin; for the disabled `--gc-sections` run test it would have assumed yes.
- Several probes use `-Werror`, so compiler warnings about ignored attributes or unsupported options become hard feature failures. That is intentional for attributes but can be sensitive to compiler diagnostics.
- CET `auto` requires both `-fcf-protection` support and `__SSE2__`; unusual x86 configurations without SSE2 will disable CET even if the assembler knows `setssbsy`.
- `--enable-cet=yes` only checks assembler support for `setssbsy`; the final flags also include `-fcf-protection -mshstk`, so compilers lacking those options can still fail later.
- The generated `config.status` performs many shell substitutions through `sed`, `awk`, and `eval`. Values containing quotes, backslashes, command substitutions, or newlines are carefully escaped in generated code, but this remains a high-risk area for portability.
- `gstdint.h` generation uses conservative guard macros and typedef fallbacks. Incorrect earlier type-probe results would become a generated public compatibility header problem.

## Unresolved Cross-Chunk References

- TLS setup and the beginning of the visibility/linker macro expansion are before line 17288.
- The full initialization of Autoconf helpers, cache variables, compiler variables, Libtool variables, and substitution lists occurs in earlier chunks.
- Definitions of `GENINSRC`, `AMDEP`, fast dependency conditionals, Darwin rpath, maintainer mode, build info, `enable_linux_futex`, `ARCH`, `XPCFLAGS`, and many type-probe variables are outside this range.
- `configure.tgt` supplies `ARCH`, `UNSUPPORTED`, `XCFLAGS`, and target-specific settings but is not part of this source span.
- The generated `config.status` uses templates and helper files outside this chunk: `config.h.in`, Makefile templates, `libitm.spec.in`, `ltmain.sh`, and `config-ml.in`.
- This report covers only this chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
