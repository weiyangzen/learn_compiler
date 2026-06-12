# Research: sources/gcc/gcc/gcov.cc

## Purpose
`gcov.cc` is the main coverage-report generator for GCC. It reads `.gcno` notes and `.gcda` execution data, reconstructs per-function control-flow/count information, aggregates that into file/function/line summaries, and emits either traditional `.gcov` text output or compressed JSON intermediate output.

## Important APIs/Data Structures
- CFG model:
  `arc_info`, `block_info`, `line_info`, `function_info`, and `source_info`.
- Coverage-specific state:
  `condition_info` for independent condition outcomes, `path_info` for prime-path coverage, and `coverage_info` for aggregated summary totals.
- Global indexes and caches:
  `functions`, `ident_to_fn`, `sources`, `names`, `processed_files`, and `source_lines`.
- Core pipeline functions:
  `process_args`, `process_file`, `create_file_names`, `read_graph_file`,
  `read_count_file`, `process_all_functions`, `solve_flow_graph`,
  `find_exception_blocks`, `find_prime_paths`, `generate_results`,
  `accumulate_line_counts`, `output_lines`, and `release_structures`.

## Control Flow
The file implements a full end-to-end pipeline.

1. Argument parsing in `process_args` sets reporting modes such as branch output, condition coverage, prime-path output, JSON output, filtering, path preservation, and colorization.
2. For each input, `process_file` derives `.gcno`/`.gcda` names with `create_file_names`, guards against duplicate processing, then loads structural data from `read_graph_file` and execution counts from `read_count_file`.
3. `read_graph_file` parses functions, blocks, arcs, conditions, paths, and line mappings from the notes file, building per-function CFG objects and source-file indexes.
4. `read_count_file` validates version/stamp/checksums against the notes data and attaches arc/condition/path counters to matching functions.
5. `process_all_functions` identifies overlapping "group" functions, drops artificial ones, sizes source-line tables, solves each function CFG with `solve_flow_graph`, marks exceptional regions, and optionally recomputes prime paths.
6. `generate_results` computes per-function summaries, accumulates per-source coverage, and emits either `.gcov` text or JSON intermediate output.
7. `release_structures` frees function/source/filter/source-text state between runs.

Within that pipeline, `solve_flow_graph` is the critical algorithmic center: it reverses arc lists into source order, seeds measured non-tree arc counts, infers block counts and missing arc counts by conservation, and marks unconditional/call-return edges. Output assembly is then handled by `add_line_counts`, `accumulate_line_counts`, `output_branch_count`, `output_conditions`, `output_path_coverage`, and `output_lines`.

## Dependencies
- Shared gcov binary format support via `gcov-io.h` and direct inclusion of `gcov-io.cc`
- GCC utility libraries for demangling, diagnostics, pretty-printing, JSON, regex filtering, hashing, graphs, and color macros
- `<zlib.h>` for compressed JSON output
- `gcov-counter`/tag conventions from the shared format layer

## Integration Points
- Consumes the gcov file formats produced by GCC/libgcov.
- Mirrors assumptions from GCC profiling code (`profile.cc`) when reconstructing counts and prime paths.
- Produces two downstream-facing formats: textual `.gcov` reports and `.gcov.json.gz` intermediate JSON.
- Integrates source-file identity, inlining locations, function filtering, and demangled-name presentation into the reporting layer.

## Risks
- The file carries a very large amount of mutable global state, making ordering assumptions and cleanup correctness important.
- Count reconstruction depends on the notes/data files matching exactly; version, stamp, or checksum drift causes explicit mismatch paths.
- The CFG solver mutates per-block successor/predecessor bookkeeping in place and must stay aligned with GCC's profiling producer logic.
- Group-function handling, inlined-source reporting, and multiple output modes make line aggregation semantics subtle.
- Prime-path recomputation intentionally depends on GCC reproducing the same CFG/path ordering as the instrumenter; divergence would silently distort path coverage.

## Test/Build Signals
- The code emits explicit diagnostics for missing notes/data files, bad magic, version mismatches, stamp mismatches, profile mismatches, corrupted files, and unsolvable graphs.
- Distinct user-visible modes exist for text, JSON, stdout, branch details, condition coverage, prime paths, filtering, and colorization, making regression testing naturally matrix-shaped.
- The JSON path uses `zlib`, md5-based filename options, and stable source-line slurping, so build/test coverage should include compressed-output and filesystem naming cases.
