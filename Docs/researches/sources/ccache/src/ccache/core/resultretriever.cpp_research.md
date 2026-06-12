# Research: sources/ccache/src/ccache/core/resultretriever.cpp
## Purpose
Restores a cached result entry into the active build’s expected output paths, including stdout/stderr replay and filesystem outputs such as objects, depfiles, split DWARF, and coverage artifacts.

## Important APIs/Data Structures
- `ResultRetriever::on_embedded_file`, `on_raw_file`, `get_dest_path`, and `write_dependency_file`.
- `WriteError` wraps output failures distinctly from generic parse/storage errors.
- Uses `Context` fields like `args_info.output_obj`, `output_dep`, `output_dwo`, `output_sd`, and feature flags such as `generating_dependencies`.

## Control Flow
- For embedded entries, stdout/stderr are replayed to the console; all other file types map through `get_dest_path` and are written to disk if the current compile expects them.
- Raw entries require a local result key, validate the sidecar size, then ask local storage to clone, hard-link, or copy the object file to the destination.
- Dependency files are special-cased so the target prefix can be rewritten to the current `dependency_target`.

## Dependencies
- Depends on `compiler/msvc.hpp` for include-stripping, `depfile.hpp`, local storage cloning helpers, filesystem/path utilities, and OS file APIs.

## Integration Points
- This is the last stage of a cache hit: it translates abstract result file types into actual outputs expected by the compiler caller.
- Tied closely to `Context::args_info` population and to `result::Deserializer` visitation.

## Risks
- `get_dest_path` intentionally drops outputs the current invocation did not request; mismatches between stored result types and `args_info` flags can silently skip files.
- Raw-file retrieval only works for local storage and updates source raw-file timestamps to preserve LRU semantics and hard-link freshness.
- Dependency-target rewriting assumes a `": "` separator pattern and a populated `dependency_target`.

## Test/Build Signals
- Contains many output-type branches and compiler-mode conditionals, so regression risk clusters around feature combinations like coverage, split DWARF, stack usage, and MSVC source dependencies.
- Explicit size checks and typed `WriteError` exceptions indicate storage corruption and output-write failures are expected test cases.
