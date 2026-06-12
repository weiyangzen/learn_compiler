# Research: sources/cmake/Modules/FindCUDA/parse_cubin.cmake

## Purpose
`parse_cubin.cmake` is a reporting helper invoked by `FindCUDA` when `CUDA_BUILD_CUBIN` is enabled. It parses textual `.cubin` output from `nvcc -cubin` and prints kernel resource usage summaries such as register count, local memory, and shared memory for each code block.

## Important APIs/data structures
- Input arrives via `input_file`.
- `file(READ ...)` loads the cubin text.
- Text is transformed into a list by replacing semicolons and splitting on `\ncode`.
- The parser scans `code { ... }` blocks and matches:
  - kernel names via `[^g]name = ([^ ]+)`
  - register usage via `reg *= *...`
  - local memory via `lmem *= *...`
  - shared memory via `smem *= *...`
- Output is emitted directly with `message(...)`; there is no returned data structure.

## Control flow
1. Read the cubin text.
2. If non-empty, escape semicolons and split the file into chunks aligned on `code` sections.
3. For each chunk that starts with `code`, split again into individual lines.
4. Inside each line set:
   - print the kernel name when a `name = ...` entry appears,
   - if not skipping the block, print register, local-memory, and shared-memory figures as they are matched,
   - print a blank line at the closing brace.

The `skip` logic is effectively dormant: code to suppress kernels whose names start with `_` is commented out, so current behavior is to report all kernels.

## Dependencies
- Invoked from `FindCUDA/run_nvcc.cmake` after a successful `-cubin` compilation pass.
- Uses only basic CMake scripting primitives and depends on NVIDIA cubin text formatting conventions.

## Integration points
- Purely observational: it does not feed values back into the build graph.
- Its console output augments build logs when developers want low-level occupancy/resource hints from generated device code.

## Risks
- Parsing is entirely format-string based; any change in cubin textual representation can break extraction.
- The regex for kernel names intentionally excludes `gname`, but it is still brittle and may miss or misread unusual entries.
- Because results are only printed, downstream tools cannot consume them structurally without log scraping.
- The script does not fail on malformed input, so misleadingly partial reports are possible.

## Test/build signals
- Successful execution is visible through `message()` lines like `Kernel:`, `Registers:`, `Local:`, and `Shared:`.
- No explicit error handling exists; an empty or mismatched file simply produces little or no output.
- This helper affects diagnostics only, not target success, unless its invocation itself fails at the CMake script level.
