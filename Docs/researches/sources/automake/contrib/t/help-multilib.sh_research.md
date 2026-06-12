# Research: sources/automake/contrib/t/help-multilib.sh

## Purpose
This test ensures that `AM_ENABLE_MULTILIB` contributes the expected `--enable-multilib` text to a generated `configure --help` screen.

## Important APIs/data structures
- Uses Automake testsuite shell API from `test-init.sh`.
- Generates minimal `configure.ac` and `aclocal.m4` files inline.
- The key assertion helper is `grep_configure_help`.

## Control flow
The script sources `test-init.sh`, writes a tiny `configure.ac` containing `AC_INIT` and `AM_ENABLE_MULTILIB`, copies `contrib/multilib/multi.m4` into `aclocal.m4`, runs `$AUTOCONF`, and searches the produced help text for the expected `--enable-multilib` description. A trailing `:` marks success.

## Dependencies
- Requires the Automake test harness from `test-init.sh`.
- Depends on `contrib/multilib/multi.m4` and a working `$AUTOCONF`.

## Integration points
This test is listed in `contrib/t/local.mk` and provides focused coverage for the user-visible help-screen integration of the multilib macro rather than full multilib builds.

## Risks
- The test is narrow: it confirms help text but not the runtime `config-ml.in` behavior.
- Any wording change in `multi.m4` help text will break the grep-based assertion.

## Test/build signals
- Success is a generated `configure` whose help output includes the expected multilib option description.
- Failure indicates either missing macro expansion or drift in the user-facing help text.
