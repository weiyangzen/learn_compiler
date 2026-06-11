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
