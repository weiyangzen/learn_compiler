# Chunk Research: chunk_e48959df0844_0003

Source path: `sources/gcc/libffi/configure`
Line range: 17218-19693

## Scope

This chunk is the generated tail of the libffi `configure` script that writes and then optionally executes `config.status`. It contains the portable shell runtime embedded into `config.status`, argument parsing for `config.status`, instantiation logic for configured files/headers/links/commands, Automake depfile bootstrapping, libtool script generation, and final handoff from `configure` to `config.status`.

## APIs and Generated Interfaces

- `config.status` command-line interface is emitted here with `--help`, `--version`, `--config`, `--quiet/--silent`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, and `--header=FILE[:TEMPLATE]` handling. Positional tags select explicit targets from the generated target map.
- Portable helper functions are embedded for `config.status`: `as_fn_error`, `as_fn_set_status`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.
- Generated substitution machinery exposes two internal AWK scripts:
  - `subs.awk`, derived from `ac_subst_vars`, expands `@VAR@` substitutions in configured files.
  - `defines.awk`, derived from `confdefs.h`, rewrites `#define` and `#undef` lines in generated headers.
- The explicit target API maps tags to outputs: `fficonfig.h`, `include/Makefile`, `include/ffi.h`, top-level `Makefile`, `testsuite/Makefile`, `man/Makefile`, `libffi.pc`, `include/ffitarget.h`, and command tags `default-1`, `depfiles`, `libtool`, `include`, and `src`.
- The generated libtool script interface declares `available_tags="CXX "` and emits both default C compiler configuration and a CXX tag configuration section.

## Control Flow

1. The chunk begins inside the here-document used to create `config.status`, setting up portable shell behavior: path separator, `IFS`, discovery of the running script path, environment sanitization, locale normalization, and portable basename/dirname/expr fallbacks.
2. It writes the main body of `config.status`, including saved invocation metadata, usage/version text, and serialized configuration state such as `srcdir`, `INSTALL`, `MKDIR_P`, `AWK`, compiler/tool variables, multilib state, target triplets, and libtool configuration variables.
3. `config.status` parses options. Recheck requests rebuild by executing the original `configure` command with `--no-create --no-recursion`; file and header options append to `CONFIG_FILES` or `CONFIG_HEADERS`; unknown options fail through `as_fn_error`.
4. If no explicit targets were requested, default `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_LINKS`, and `CONFIG_COMMANDS` are restored from the serialized defaults.
5. A temporary build-tree directory is created under `./confXXXXXX` or `./conf$$-$RANDOM`, with traps to remove it unless `--debug` was used.
6. If `CONFIG_FILES` is non-empty, substitution AWK code is built. The script chooses a delimiter absent from the substitution data, emits escaped string data in bounded chunks, normalizes carriage returns for Cygwin/awk behavior, and optionally installs a `VPATH` sed cleanup when `srcdir=.`.
7. If `CONFIG_HEADERS` is non-empty, `confdefs.h` is converted into `defines.awk`, preserving function-like macros and backslash-newline continuations. Later header generation runs this AWK script against header templates.
8. The main instantiation loop iterates over combined tagged work from files, headers, links, and commands. It resolves mode (`:F`, `:H`, `:L`, `:C`), parses source/input lists, creates output directories, computes build/source-relative path variables, then dispatches mode-specific generation.
9. File generation applies sed substitutions for path variables and optional `datarootdir` compatibility substitutions, pipes through `subs.awk`, writes to a temporary output, warns about unresolved `datarootdir` use, and atomically moves the result to the target.
10. Header generation prefixes the generated-input comment, runs `defines.awk`, avoids rewriting unchanged headers by `diff`, and writes an Automake `stamp-hN` file.
11. Link generation resolves source paths relative to `srcdir`, removes the destination, then tries symlink, hard link, and copy in that order.
12. Command generation dispatches special cases:
    - `default-1` sources `${multi_basedir}/config-ml.in` when the top-level `Makefile` was regenerated.
    - `depfiles` creates missing Automake dependency include files as `# dummy`.
    - `libtool` emits the complete libtool script from quoted configuration values and `ltmain.sh`.
    - `include` and `src` create the include/source directories needed by generated libffi headers.
13. After writing `config.status`, `configure` checks write success, temporarily closes its `config.log` file descriptor, runs `$SHELL $CONFIG_STATUS` unless `no_create=yes`, reopens `config.log`, and reports any unrecognized options if option checking is enabled.

## State and Data

- Persistent outputs produced through this chunk include `$CONFIG_STATUS`, configured files, configured headers, configured links, `libtool`, `include`, `src`, `src/$TARGETDIR`, Automake dependency files, and header stamp files.
- Temporary state includes `conf$$*` probes, `conf$$subs.sh`, `conf$$subs.awk`, `ac_tmp/subs1.awk`, `ac_tmp/subs.awk`, `ac_tmp/defines.awk`, `ac_tmp/out`, and `${ofile}T` for libtool generation.
- Serialized configure state is extensive. Important families include compiler selections (`CC`, `CXX`, `GFORTRAN`, `GDC`), build/host/target variables, libtool mode flags (`enable_shared`, `enable_static`, `pic_mode`, `fast_install`), tool paths (`SED`, `GREP`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`), linker/archive command templates, library path and rpath policy, and CXX-specific variants of those variables.
- File descriptor state is important: fd 6 is status/progress output, fd 5 is `config.log`, and `configure` redirects fd 5 to `/dev/null` while invoking `config.status` to avoid DOS file-locking issues.
- Shell behavior state is normalized through `LC_ALL=C`, `LANGUAGE=C`, unset `CDPATH`, unset nuisance environment variables, and zsh `NO_GLOB_SUBST` where needed.

## Dependencies

- Requires portable POSIX shell utilities: `sed`, `awk`, `expr`, `grep`, `tr`, `diff`, `mkdir`, `rm`, `mv`, `cp`, `ln`, `chmod`, `hostname` or `uname`, plus shell features probed at runtime.
- Depends on earlier chunks to define `CONFIG_STATUS`, `as_write_fail`, `ac_write_fail`, `as_echo`, `as_nl`, `PATH_SEPARATOR` context, `ac_config_files`, `ac_config_headers`, `ac_config_links`, `ac_config_commands`, `ac_configure_args`, `ac_subst_vars`, `confdefs.h`, and all serialized libtool/configure variables.
- Depends on project files and templates outside this chunk: configured `.in` files, `confdefs.h`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- The `include/ffitarget.h` link depends on `src/$TARGETDIR/ffitarget.h`, where `TARGETDIR` is set before this chunk or serialized into `config.status`.
- Libtool generation depends on earlier libtool probes and substitutions producing both default and CXX-specific variables.

## Risks and Edge Cases

- This is generated Autoconf/Libtool shell code; manual edits are fragile because quoting depth, here-document boundaries, and delayed variable expansion are tightly coupled.
- Many code paths use `eval` and shell-generated scripts (`conf$$subs.sh`, sed substitutions, libtool command templates). Incorrect quoting in earlier variable values can break generation or change execution semantics.
- The substitution delimiter is selected by repeated probing. Extremely pathological substitution values can exhaust retries and fail with `could not make $CONFIG_STATUS`.
- File generation deletes targets before moving temporary outputs into place. A failed `mv` after `rm -f "$ac_file"` can leave an output missing.
- Header generation handles unchanged files carefully, but missing input templates or broken `defines.awk` generation abort configuration.
- Link generation removes the destination before attempting symlink/hardlink/copy. If all three fail, the original destination is gone.
- `depfiles` scans generated Makefiles using sed/grep assumptions about Automake comments and dependency include syntax; heavily post-processed Makefiles may be skipped or parsed incorrectly.
- The libtool generation path depends on `ltmain.sh` containing the marker `# Generated shell functions inserted here`. If the marker is absent or the file is unreadable, libtool creation fails.
- Platform-specific workarounds exist for Cygwin carriage returns, DJGPP CR/LF handling, AIX collect2 behavior, zsh glob substitution, SunOS default assignment behavior, DOS config.log locking, and shells lacking efficient append/arithmetic. These branches are high compatibility surface.

## Unresolved Cross-Chunk References

- The start of this chunk continues from prior `config.status` generation; earlier chunks define the opening here-doc state, `CONFIG_STATUS`, and many `ac_*`/`lt_*` variables used here.
- Feature-test results and `confdefs.h` contents are defined before this range. This chunk only serializes and consumes them for output generation.
- The full list of `ac_subst_vars` comes from earlier configure logic and determines what `subs.awk` substitutes.
- The source templates for generated files (`Makefile.in`, `include/ffi.h.in`, `libffi.pc.in`, and others) are not visible here.
- Libtool behavior after the generated helper insertion is mostly delegated to `$ac_aux_dir/ltmain.sh`; this chunk controls assembly and configuration values, not the full runtime implementation.
- The end of the overall `configure` file appears at line 19693, but the meaning of `no_create`, `silent`, `ac_unrecognized_opts`, and `enable_option_checking` comes from earlier option parsing chunks.
