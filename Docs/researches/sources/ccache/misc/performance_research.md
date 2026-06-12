# Research: sources/ccache/misc/performance

## Purpose
This benchmarking utility measures median compile times with and without ccache across preprocessor, direct, and depend modes to estimate speedup and overhead.

## Important APIs/Data Structures
- Option parsing via `optparse.OptionParser`.
- Phase list: `PHASES` covers plain compilation plus miss/hit cycles for preprocessor, direct, and direct+depend modes.
- Core helpers: `progress`, `recreate_dir`, `test`, `print_result_as_text`, `print_result_as_xml`, `find_in_path`.

## Control Flow
`main` parses options, resolves the real compiler, rejects compilers that appear to be symlinked to ccache, prints configuration, creates a temp working tree, and calls `test`. `test` clones the source file into many unique variants, sets ccache-related environment variables, warms the disk cache, runs each benchmark phase with appropriate `CCACHE_NODIRECT` or `CCACHE_DEPEND` settings, takes medians, and returns the results for text or XML rendering.

## Dependencies
It depends on Python’s standard library plus a working compiler, a ccache binary, and a writable temporary directory.

## Integration Points
- Useful for manual performance investigations of argument-processing and caching behavior.
- Exercises runtime environment knobs that map directly onto ccache feature flags.

## Risks
The tool uses many subprocess invocations and measures wall-clock time, so results are noisy and environment-sensitive. It also writes and deletes sizable temporary directories proportional to the sample count.

## Test/Build Signals
The final timing table or XML output is the signal. A nonzero subprocess result aborts the benchmark immediately with an error.
