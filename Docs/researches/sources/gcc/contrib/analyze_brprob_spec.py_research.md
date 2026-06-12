# Research: sources/gcc/contrib/analyze_brprob_spec.py

## Purpose
Batch wrapper around `analyze_brprob.py` for SPEC-style benchmark directory trees. It collects all `.profile` files per benchmark, concatenates them into a temporary aggregate, and invokes the main branch-probability analyzer once per benchmark.

## Important APIs/data structures
- CLI arguments: benchmark root `location`, sort mode, optional `predict.def`, verbose flag.
- `script_location`: used to find sibling `analyze_brprob.py`.
- Temporary file handling through `tempfile.NamedTemporaryFile(delete=False)`.

## Control flow
The script lists immediate benchmark directories under the supplied root. For each benchmark, it recursively walks the subtree, gathers files ending in `.profile`, concatenates their raw bytes into one temporary file, prints a centered benchmark banner, and calls the sibling analyzer via `subprocess.check_call`.

After the child analyzer exits, it flushes stdout and removes the temporary file. Benchmarks with no `.profile` files are skipped silently.

## Dependencies
- Standard library: `sys`, `os`, `subprocess`, `tempfile`, `argparse`.
- Requires `analyze_brprob.py` to be present next to this script and executable.
- Depends on a SPEC-like directory hierarchy containing GCC `.profile` dump files.

## Integration points
- Sits one level above `analyze_brprob.py` for large benchmark suites.
- Optional `--def-file` and `--verbose` flags are forwarded unchanged to the per-benchmark analyzer.
- Useful when comparing heuristic behavior across benchmark families rather than a single application run.

## Risks
- Concatenates all dumps for a benchmark into one temp file, so very large benchmark suites may consume noticeable disk I/O and temporary storage.
- Uses raw recursive `os.walk` and a sibling-script path assumption rather than an importable API.
- Failure of one benchmark’s `subprocess.check_call` stops the entire batch.

## Test/build signals
- Correct operation is visible as one titled output block per benchmark with `.profile` content.
- Exit status is inherited from the called analyzer, so nonzero results indicate parsing or subprocess failures.
- Temporary-file cleanup is an operational signal; leaked temp files would suggest interruption or crash paths.
