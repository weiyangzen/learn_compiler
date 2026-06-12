# Research: sources/automake/m4/depout.m4

## Purpose
`depout.m4` injects post-configure commands that bootstrap dependency include fragments for Automake-generated makefiles when automatic dependency tracking is enabled.

## Important APIs/Data Structures
- Macros: `_AM_OUTPUT_DEPENDENCY_COMMANDS` and `AM_OUTPUT_DEPENDENCY_COMMANDS`.
- Uses `CONFIG_FILES` as the source list of generated makefiles to inspect.
- Internal shell state includes `am_mf`, `am_dirpart`, `am_filepart`, and `am_rc`.

## Control Flow
- `_AM_OUTPUT_DEPENDENCY_COMMANDS` iterates over configured output files, strips target suffixes, and filters to only those makefiles containing an `am--depfiles` marker.
- For each such makefile it changes into the file's directory and pipes the makefile through `$MAKE -f - am--depfiles` after removing include markers.
- If any bootstrap step fails, it emits a configure-time fatal message with recovery hints.
- `AM_OUTPUT_DEPENDENCY_COMMANDS` wraps this logic in `AC_CONFIG_COMMANDS([depfiles], ...)` and only runs it when dependency tracking is enabled.

## Dependencies
- Depends on `AM_RUN_LOG`, `sed`, `grep`, `rm`, and `${MAKE-make}`.
- Works in tandem with `m4/depend.m4`, which selects modes and creates dependency-related substitutions.
- Consumes markers embedded in Automake-generated `Makefile.in` content.

## Integration Points
- Required by `_AM_DEPENDENCIES`, so dependency probing and fragment bootstrapping are coupled.
- Runs during `config.status`, not just during initial `configure` generation.
- Ensures generated makefiles can include dependency fragments immediately on the first build.

## Risks
- Assumes specific markers and makefile structure; if Automake template output changes, this bootstrapper must stay in sync.
- Non-GNU make implementations are a known failure source, called out directly in the fatal message.
- The quoting workaround around `CONFIG_FILES` exists for older Autoconf behavior, so compatibility cleanup must be done carefully.

## Test/Build Signals
- The clearest signal is successful generation of `.Po`/`.Plo` fragments after running `configure`.
- Failures produce an explicit configure error mentioning `gmake` and `--disable-dependency-tracking`.
- Because it runs through `AC_CONFIG_COMMANDS`, rerunning `config.status` also exercises this path.
