# Research: sources/automake/m4/auxdir.m4

## Purpose
`auxdir.m4` normalizes Autoconf's auxiliary directory into an absolute path so Automake helper scripts can be invoked safely from subdirectories and VPATH builds.

## Important APIs/Data Structures
- Public macro: `AM_AUX_DIR_EXPAND`.
- Key variable: `am_aux_dir`, derived from Autoconf's `ac_aux_dir`.
- Requires `AC_CONFIG_AUX_DIR_DEFAULT`.

## Control Flow
- On expansion, the macro requires Autoconf's auxiliary-directory defaulting and then replaces `am_aux_dir` with ``cd "$ac_aux_dir" && pwd``.
- There is no branching beyond the shell command itself; the purpose is normalization, not discovery.

## Dependencies
- Depends on Autoconf's `ac_aux_dir` contract.
- Uses `pwd` via the shell.
- Consumed by many other Automake macros that need helper-script paths.

## Integration Points
- Required by `m4/ar-lib.m4`, `m4/install-sh.m4`, `m4/missing.m4`, and `m4/prog-cc-c-o.m4`.
- Makes helper invocations like `$am_aux_dir/missing` safe from subdirectories.
- Underpins configure substitutions that point at distributed scripts in `sources/automake/lib/`.

## Risks
- Absolute paths make configured trees less movable without reconfiguration, which the file documents as the tradeoff.
- Any change here affects nearly every auxiliary-script path Automake emits.
- Broken `pwd` semantics or unusual shells could impact all dependent macros.

## Test/Build Signals
- Configure output that correctly locates helper scripts from subdirectories is the practical signal.
- Dependent macros fail quickly if `am_aux_dir` is wrong, so integration breakage is usually obvious.
- The absence of complex logic makes cross-directory invocation correctness the key validation target.
