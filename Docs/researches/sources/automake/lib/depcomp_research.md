# Research: sources/automake/lib/depcomp

## Purpose
`depcomp` is Automake's compiler-wrapper for dependency extraction. Generated build rules invoke it around compilation commands so dependency files are emitted in a uniform format even when compilers differ widely in how they report header usage.

## Important APIs/Data Structures
- Shell functions `set_dir_from`, `set_base_from`, `make_dummy_depfile`, and `aix_post_process_depfile` provide path parsing and common dependency-file handling.
- Key environment inputs are `depmode`, `source`, `object`, `DEPDIR`, `depfile`, `tmpdepfile`, and `libtool`.
- The script encodes a large `case "$depmode"` dispatch covering compiler-specific strategies such as GCC-style side effects, HP, AIX, MSVC/MSYS, XLC, and explicit fallback modes.
- Shared shell state such as `dir`, `base`, `tab`, `nl`, `upper`, `lower`, and `alpha` supports portable text rewriting and path synthesis.

## Control Flow
- The entry path handles `--help` and `--version`, then rejects calls that omit the required Automake-provided environment variables.
- Early normalization branches special-case some modes (`hp`, `dashXmstdout`, `msvcmsys`, `msvc7msys`, `xlc`) before the main depmode dispatcher.
- The main mode switch runs the compiler, captures or rewrites dependency output, validates whether a depfile was produced, and falls back to `make_dummy_depfile` if the compiler emitted nothing.
- Many branches post-process compiler output with `sed` so the target always becomes the expected object file and so deleted headers do not break later `make` includes.

## Dependencies
- External tools include the shell, `sed`, `grep`, `mkdir`, `mv`, `rm`, and in some modes `sleep`.
- It depends on Automake-generated configure logic to choose `depmode` and provide the wrapper location from `m4/depend.m4` and `m4/depout.m4`.
- It assumes the actual compiler command is passed after Automake has populated the environment variables above.

## Integration Points
- `m4/depend.m4` probes candidate modes by invoking this script in a scratch tree, then substitutes the winning `DEPMODE` back into generated makefiles.
- `m4/depout.m4` bootstraps initial `.Po` and `.Plo` fragments whose recipes ultimately include `depcomp`.
- Distributed as an executable helper via `sources/automake/lib/local.mk`, so `automake --add-missing` can install it into downstream projects.

## Risks
- The file is compiler- and platform-compatibility heavy; even small edits can regress obscure toolchains or path conventions.
- Most behavior is string-rewrite based, so unusual compiler diagnostics or dependency syntax can silently select bad includes or dummy depfiles.
- Relative-path assumptions are deliberately normalized in some branches but not all, so VPATH and libtool combinations are sensitive.

## Test/Build Signals
- `_AM_DEPENDENCIES` in `m4/depend.m4` is the primary build signal: configure actually runs `depcomp` against synthetic sources and only accepts modes whose output passes `grep` and `make` checks.
- Successful integration is visible when generated makefiles can include `.Po`/`.Plo` fragments and incremental rebuilds respond to header changes.
- Distribution/install coverage comes from `sources/automake/lib/local.mk`, which marks the helper executable and checks executability in `installcheck-local`.
