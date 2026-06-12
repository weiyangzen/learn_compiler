# Research: sources/gcc/contrib/filter_gcc_for_doxygen

## Purpose
`filter_gcc_for_doxygen` is a tiny shell wrapper that adapts GCC source files for Doxygen by delegating to `filter_params.py`. Its role is integration glue for Doxygen's `FILTER_PATTERNS` or equivalent configuration.

## Important APIs/Data Structures
The script has no internal data structures beyond `dir=\`dirname $0\`` to locate the sibling Python filter. Its effective API is: take a source-file path as `$1`, run `python3 $dir/filter_params.py $1`, and emit transformed source to stdout.

## Control Flow
Execution is linear: compute the script directory, invoke the Python helper with the provided source path, and exit `0`. There is no argument validation or fallback behavior.

## Dependencies
It depends on `/bin/sh`, `dirname`, `env`, `python3`, and the sibling `filter_params.py`. Doxygen or another documentation tool is the expected caller.

## Integration Points
The file comment explicitly says it is listed in the Doxyfile. It therefore integrates GCC's documentation-generation flow with the regex-based source rewriting performed by `filter_params.py`.

## Risks
The wrapper blindly assumes `python3` and the sibling script are available and successful. Because it passes through only one argument, any richer filtering configuration must be handled in `filter_params.py` or by Doxygen itself.

## Test/Build Signals
There is no standalone test coverage here. Successful documentation preprocessing is the primary signal, and failures would appear as Doxygen filter errors or malformed generated docs.
