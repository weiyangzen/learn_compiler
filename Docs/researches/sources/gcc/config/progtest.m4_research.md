# Research: sources/gcc/config/progtest.m4

## Purpose
`progtest.m4` implements path lookup for external programs when simple name discovery is not enough and candidates must pass a custom behavioral test.

## Important APIs/Data Structures
The macro `AM_PATH_PROG_WITH_TEST` sets up `PATH_SEPARATOR`, determines how to test executability in `ac_executable_p`, caches the result in `ac_cv_path_<VAR>`, and substitutes the caller-named variable.

## Control Flow
The macro first discovers whether the host path separator is `:` or `;`, then determines whether `test -x` is reliable. It extracts the first word of the candidate program expression, honors an absolute user override, otherwise iterates through the chosen path list and executable suffixes, and only accepts a program if the caller-provided test expression succeeds. If nothing matches, it optionally installs a fallback value from the fourth argument.

## Dependencies
This helper depends on shell execution, filesystem probing, and the caller supplying a test expression that is safe and meaningful in the current environment.

## Integration Points
`po.m4` uses this macro to find GNU-compatible `msgfmt`, `xgettext`, and `msgmerge` rather than merely any binaries with those names.

## Risks
The caller-supplied test body runs during discovery, so slow or side-effectful tests can make configure brittle. The caching key is tied to the variable name, which means changing the test expression without changing the variable can leave stale results.

## Test/Build Signals
Configure output shows `checking for <program>`. A positive result means both path lookup and the caller’s behavioral predicate succeeded.
