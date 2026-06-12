# Research: sources/gcc/gcc/testsuite/lib/verify-sarif-file.py

## Purpose
Implements a minimal smoke check used by testsuite directives to confirm that a generated SARIF file is UTF-8 decodable and parseable as JSON.

## Important APIs/Data Structures
The script has no functions; it reads the target path from `sys.argv[1]`, opens the file with `encoding='utf-8'`, and passes the stream to `json.load`. `sys.tracebacklimit = 0` suppresses Python stack traces so tests produce concise failure output.

## Control Flow
Execution is linear: import modules, disable traceback noise, read the filename argument, open the file, and parse JSON. Any decoding or parse error causes a nonzero exit and therefore test failure.

## Dependencies
Uses standard library `json` and `sys`.

## Integration Points
Referenced by GCC dg directives through `verify-sarif-file`, typically after C or C++ tests emit `.sarif` files. It complements richer pytest checks by catching the earliest possible file-format failures.

## Risks
The script validates only encoding and JSON syntax, not SARIF schema compliance or semantic correctness. It also assumes the harness always passes exactly one filename argument.

## Test/Build Signals
Passing this script means the SARIF sink produced a file that is both present enough to open and syntactically valid JSON. Failure strongly suggests truncated output, incorrect encoding, or broken file generation.
