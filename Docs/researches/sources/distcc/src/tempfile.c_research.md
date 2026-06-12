# Research: sources/distcc/src/tempfile.c

## Purpose
Creates and manages temporary files and directories used by distcc jobs, plus persistent per-user directories for lock and state files.

## Important APIs/data structures
- Temp-directory helpers: `dcc_mk_tmpdir()`, `dcc_mkdir()`, `dcc_get_new_tmpdir()`, `dcc_get_tmp_top()`, `dcc_mk_tmp_ancestor_dirs()`.
- Persistent directory helpers: `dcc_get_top_dir()`, `dcc_get_subdir()`, `dcc_get_lock_dir()`, `dcc_get_state_dir()`.
- Temp-file helper: `dcc_make_tmpnam()`.
- Cleanup registration is delegated to `dcc_add_cleanup()`.

## Control flow
The module chooses a temp root from `TMPDIR` or `/tmp`, creates unique per-job directories with `mkdtemp()` semantics, and creates secure temp files with `O_CREAT|O_EXCL` names derived from pid and time-based random bits. Persistent directories default to `$DISTCC_DIR` or `$HOME/.distcc` and are lazily cached after creation. Ancestor directory creation uses a fast optimistic path first and then a pessimistic component-by-component fallback.

## Dependencies
Relies on cleanup infrastructure, `snprintf`-style path construction, exit codes, and some platform branches such as a local `mkdtemp()` fallback and Cygwin temp-path handling.

## Integration points
Nearly every runtime path uses this module for temp object/stderr/deps files, lock directories, or state directories. `serve.c`, `state.c`, `timefile.c`, and lock-related code all depend on it.

## Risks
Tempfile naming is security-sensitive. The implementation tries to avoid classic races with `O_EXCL`, but comments explicitly note remaining tmpreaper/timing caveats. Directory caches are process-global and assume stable environment variables.

## Test/build signals
Signals include successful creation and cleanup of temp files/directories, correct fallback to `/tmp`, and creation of `~/.distcc/{lock,state}` when absent. Failures usually surface quickly as I/O errors in higher-level job handling.
