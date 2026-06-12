# Research: sources/gcc/contrib/bpf-vmtest-tool/utils.py

## Purpose
Tiny subprocess utility layer shared by the BPF vmtest tool. It normalizes command lists, centralizes logging of command execution, and re-raises subprocess failures after recording stdout/stderr.

## Important APIs/data structures
- `run_command(cmd: list[str], stream_output: bool = False, **kwargs)`.
- Module logger `logger`.
- Command cleaning step: coerces all command items to strings and drops empty/whitespace-only elements.

## Control flow
`run_command` converts the incoming command into a sanitized string list, chooses whether to capture output based on `stream_output`, and calls `subprocess.run` with `check=True` and `shell=False`. On success it optionally logs stdout/stderr and returns the `CompletedProcess`. On `CalledProcessError` it logs the exception and captured streams when available, then re-raises.

## Dependencies
- Standard library: `subprocess`, `logging`, `typing`.

## Integration points
- Used by `bpf.py` for BPF compilation, skeleton generation, and loader compilation.
- Used by `kernel.py` for tar extraction and kernel/libbpf/bpftool builds.
- Encapsulates the subprocess contract for most shell-outs in the vmtest tool.

## Risks
- Empty-string filtering can mask caller bugs by silently dropping malformed arguments.
- When `stream_output=True`, stdout/stderr are not captured, so post-failure diagnostics depend on the subprocess inheriting the parent streams.
- The helper does not apply timeouts or command-specific retries.

## Test/build signals
- Successful callers receive standard `CompletedProcess` objects.
- Debug logs provide the best traceability signal for command construction.
- Raised `CalledProcessError` is the mechanism upstream code uses to convert build/runtime failures into CLI exits.
