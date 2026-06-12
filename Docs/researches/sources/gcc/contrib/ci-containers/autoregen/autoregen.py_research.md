# Research: sources/gcc/contrib/ci-containers/autoregen/autoregen.py

## Purpose
Regenerates Autotools- and AutoGen-managed files across GCC or binutils-gdb trees in a consistent way. It is aimed at buildbots and developers who need to verify that checked-in generated files match current source inputs.

## Important APIs/data structures
- Tool-name preference lists: `AUTOCONF_NAMES`, `AUTOMAKE_NAMES`, `ACLOCAL_NAMES`, `AUTOHEADER_NAMES`, `AUTORECONF_NAMES`.
- Selected binaries and environment map: `AUTOCONF_BIN`, `AUTOMAKE_BIN`, `ACLOCAL_BIN`, `AUTOHEADER_BIN`, `AUTORECONF_BIN`, `EXTRA_ENV`, `ENV`.
- Policy lists: `SKIP_DIRS`, `MANUAL_CONF_DIRS`.
- Helper functions: `run_shell`, `regenerate_with_autoreconf`, `regenerate_with_autogen`, `regenerate_manually`.
- Discovered directory lists: `config_folders`, `autogen_folders`.

## Control flow
At import-time script execution, it selects the first available versioned autotools binaries, prints their versions, and shows the extra environment overrides. It then walks the repository to collect directories containing `configure.ac` and directories containing `Makefile.tpl`.

All AutoGen directories are visited first and regenerated with `autogen Makefile.def`. Then each `configure.ac` directory is processed unless it is on the skip list. Some directories, including repository root and `fixincludes`, are regenerated manually through explicit `aclocal`, `autoheader`, `automake`, and `autoconf` sequencing; the rest use `autoreconf -f`.

## Dependencies
- Standard library: `os`, `shutil`, `subprocess`, `pathlib`.
- External tools: autoconf, automake, aclocal, autoheader, autoreconf, autogen.

## Integration points
- Directly relevant to validating edits to `configure.ac` and other generated-build inputs.
- Can be used in container or CI workflows to ensure regenerated artifacts are reproducible and checked in.

## Risks
- Executes external tooling across the whole repo from top-level discovery, so it is broad-impact and not limited to one subdirectory.
- It changes directories repeatedly and relies on process-global `folder` state inside helper functions.
- Tool selection uses the first matching executable on PATH, which may vary across environments.

## Test/build signals
- Successful execution prints each command prefixed by `+` and each entered directory.
- Autotool version output at startup is an explicit reproducibility signal.
- Failures stop immediately via `check_returncode`, which is appropriate for CI regeneration checks.
