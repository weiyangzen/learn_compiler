# Research: sources/binutils-gdb/libiberty/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/libiberty/configure`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/libiberty/configure/chunk-4b765efa3b24-00001-of-00002_research.md` |
| 2 | 262144-265802 | `Docs/researches/chunks/sources/binutils-gdb/libiberty/configure/chunk-4b765efa3b24-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4b765efa3b24-00001-of-00002`

## `sources/binutils-gdb/libiberty/configure`

Purpose: generated Autoconf 2.69 driver for `libiberty`, responsible for probing the host/build/target environment, selecting replacement objects, generating `config.h`, `Makefile`, `testsuite/Makefile`, `xhost-mkfrag`, and emitting `config.status`/`config.log`. This chunk shows both generic Autoconf scaffolding and libiberty-specific policy.

Important symbols/configuration:
- Core configure state: `build/host/target`, `cross_compiling`, `srcdir`, `libiberty_topdir`, `ac_aux_dir`.
- User-facing options in `ac_user_opts`: `--with-target-subdir`, `--with-build-subdir`, `--with-cross-host`, `--with-newlib`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-install-libiberty`, `--enable-largefile`, `--enable-cet`.
- Substitutions in `ac_subst_vars` include ABI/build-sensitive outputs such as `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `LLVM_CONFIG`, `pexecute`, `target_header_dir`, `INSTALL_DEST`, `HWCAP_CFLAGS`, `ac_libiberty_warn_cflags`.
- Generated config defines cover portability and ABI details: `STDC_HEADERS`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, `WORDS_BIGENDIAN`, `SIZEOF_*`, `UNSIGNED_64BIT_TYPE`, `HAVE_INTPTR_T`/fallback typedefs, `HAVE_MMAP`, `HAVE_X86_SHA1_HW_SUPPORT`, CET-related flags via make substitutions.
- Replacement-object machinery: `LIBOBJS` is populated either by generic function checks or by host/target presets for `newlib`, MinGW, DJGPP, VxWorks, etc.

Dependencies:
- External helper scripts under the tree: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `move-if-change`.
- Toolchain/program probes: `CC`, `CPP`, `AR`, `RANLIB`, `MAKEINFO`, `PERL`, `grep`, `egrep`, optionally `llvm-config`.
- Relies heavily on compiler/assembler/linker behavior for feature tests: executable/object suffixes, `-c -o`, C89 mode, warning flags, PIC mode, large-file support, endianness, CET, LTO plugin support, SHA intrinsics.

Integration role:
- This is the portability gate for `libiberty` inside larger GCC/binutils-style multi-tree builds. `with_target_subdir`, `with_build_subdir`, `with_cross_host`, and `with_newlib` show it is designed to run both as a native convenience library and as a target-side support library.
- Host-specific make fragment selection (`mh-aix`, `mh-cxux7`, `mh-fbsd21`, `mh-openedition`, `mh-windows`) is appended into `xhost-mkfrag`, then exposed as `host_makefile_frag`.
- `pexecute` backend is selected by host family (`pex-win32`, `pex-djgpp`, `pex-msdos`, `pex-unix`), affecting process-launch behavior across platforms.
- Installation policy switches `INSTALL_DEST` between `libdir` and `tooldir` for cross setups, and `target_header_dir` is only populated when `--enable-install-libiberty` is enabled.

Risks:
- This is generated code; manual edits are fragile and will be overwritten by regenerating from Autoconf inputs.
- Many probes are runtime tests (`ac_fn_c_try_run`); cross builds fall back to guesses or skip checks, so cache values can materially change behavior.
- CET logic is strict on x86 Linux: `--enable-cet` can hard-fail if compiler/assembler/linker/host behavior is insufficient.
- LTO/plugin detection is heuristic and split between clang (`LLVMgold.so`) and GCC (`liblto_plugin.so` family); archive tool compatibility is validated, but mismatched `ar`/`ranlib` setups remain a likely failure point.
- Host-special-casing for `LIBOBJS` is extensive; portability bugs can hide in these preset branches because they bypass normal probing.
- ABI-sensitive outputs such as `WORDS_BIGENDIAN`, type sizes, `intptr_t`/`uintptr_t`, `PICFLAG`, and large-file macros directly affect compiled library behavior.

Study notes:
- Read this as two layers: generic Autoconf helpers (`as_fn_*`, `ac_fn_*`) and libiberty policy blocks starting around option-specific logic.
- The most project-specific areas in this chunk are: multilib/shared/PIC handling, CET and plugin detection, host fragment generation, replacement-function selection, and config-header type/feature definitions.
- `config.log`, `confdefs.h`, `LIBOBJS`, and `temp-frag`/`xhost-mkfrag` are the key artifacts to trace when debugging a configuration mismatch.
- This chunk is only a partial view; it already includes `config.status` generation setup, but the full emitted script and tail-end actions are not visible here.

### Chunk 2: `chunk-4b765efa3b24-00002-of-00002`

## `sources/binutils-gdb/libiberty/configure` (chunk)

**Purpose**
This chunk is the late-stage output-generation and handoff logic of the generated `configure` script. It materializes configured files and headers, runs post-generation commands, optionally invokes multilib handling, and then launches `config.status` to finalize outputs.

**Important symbols / configuration**
- `ac_file`, `ac_mode`: drive what kind of target is being produced.
  - `:H` handles `CONFIG_HEADER` generation.
  - `:C` logs execution of config commands.
  - earlier templated file output is finalized into `$ac_tmp/out` and moved into place.
- `ac_tmp/out`, `ac_tmp/config.h`: temporary output files used before atomic replacement.
- `ac_file_inputs`: source templates/input files for substitution or header generation.
- `AWK`, `SHELL`, `sed`, `diff`, `mv`, `rm`, `cat`: required host tools for substitution and file replacement.
- `CONFIG_STATUS`: invoked near the end to perform `config.status` work after `configure` has emitted the script body.
- `CONFIG_FILES`, `CONFIG_HEADERS`, `with_target_subdir`, `ORIGINAL_LD_FOR_MULTILIBS`, `LD`, `libiberty_topdir`: affect post-processing and multilib behavior.
- `ac_datarootdir_hack`, `ac_datarootdir_seen`: guard a warning for unresolved `${datarootdir}` references.

**Dependencies**
- Generated awk helpers in `$ac_tmp/subs.awk` and `$ac_tmp/defines.awk`.
- `${libiberty_topdir}/config-ml.in`, sourced when multilib/target-subdir handling is active.
- `config.status`, which is executed as a separate shell process.
- Shell helper functions/macros such as `as_fn_error`, `as_fn_exit`, `as_echo`, and `as_lineno`.

**Integration role**
- Finalizes substituted config files by writing to a temp file, warning on unresolved `datarootdir`, then replacing the destination.
- For config headers, regenerates `config.h`-style output and only overwrites the destination if `diff` shows changes, which avoids needless rebuild churn.
- For command-mode entries, emits execution logging.
- In the `"default":C` case, updates `stamp-h` when headers exist and optionally sources `config-ml.in` to apply multilib-specific Makefile handling.
- Closes FD 5 before invoking `config.status` so DOS-like environments can reopen `config.log`, then restores logging afterward.

**Risks**
- Heavy reliance on external POSIX tool behavior (`sed`, `awk`, `diff`, shell redirection) makes portability sensitive.
- The `eval '$AWK -f "$ac_tmp/defines.awk"' "$ac_file_inputs"` path is generated-tooling idiom; if inputs are malformed, quoting/evaluation issues become harder to reason about.
- Silent misconfiguration is still possible if unresolved variables other than `datarootdir` survive substitution.
- Sourcing `config-ml.in` mutates shell state in-process; multilib bugs here can affect later Makefile generation.
- The DOS/logfile workaround is narrowly targeted and easy to miss when debugging logging behavior.

**Study notes**
- This is generated Autoconf shell, so readability is secondary to portability and template expansion.
- The chunk is a good reference for how Autoconf avoids unnecessary header rewrites and delegates final file emission to `config.status`.
- If tracing build-generation problems, inspect:
  - temp awk scripts under `$ac_tmp`
  - whether `config.status` succeeds
  - whether `${datarootdir}` or multilib variables are left unset
  - whether `config-ml.in` is entered via `with_target_subdir`.
