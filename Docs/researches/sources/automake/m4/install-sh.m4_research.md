# Research: sources/automake/m4/install-sh.m4

## Purpose
`install-sh.m4` defines the `install_sh` substitution used by configure-generated files to invoke Automake's portable `install-sh` helper.

## Important APIs/Data Structures
- Public macro: `AM_PROG_INSTALL_SH`.
- Substituted variable: `install_sh`.
- Depends on `am_aux_dir` from `AM_AUX_DIR_EXPAND`.

## Control Flow
- The macro requires auxiliary-directory expansion.
- If `install_sh` was not already set, it constructs a shell command string pointing at `$am_aux_dir/install-sh`, quoting the path if it contains spaces or tabs.
- It then exports the variable with `AC_SUBST`.

## Dependencies
- Depends on `m4/auxdir.m4` and the distributed helper `sources/automake/lib/install-sh`.
- Uses only simple shell branching and `AC_SUBST`.
- Consumed during configure generation.

## Integration Points
- `m4/init.m4` and `m4/strip.m4` rely on this macro.
- Generated makefiles use `$(install_sh)` or `INSTALL_STRIP_PROGRAM` derived from it.
- Packaging of the actual helper is handled in `sources/automake/lib/local.mk`.

## Risks
- Incorrect quoting would break installs on paths containing spaces.
- The macro assumes the auxiliary script is present in the configured helper directory.
- Because it only sets the variable if unset, caller overrides can change behavior significantly.

## Test/Build Signals
- Configure output should substitute a usable `install_sh` command.
- `make install` and `make install-strip` succeeding on systems with odd native installers are practical validation.
- The helper's presence and executability are enforced separately by `lib/local.mk`.
