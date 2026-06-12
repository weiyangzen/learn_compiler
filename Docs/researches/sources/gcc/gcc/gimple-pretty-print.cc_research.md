# Research: sources/gcc/gcc/gimple-pretty-print.cc

## Purpose
This file is GCC’s main formatter for GIMPLE statements, sequences, and basic blocks. It converts internal IR structures into human-readable dumps, raw diagnostic forms, DOT graph labels, and SARIF-compatible serialized text. It is the central presentation layer for GIMPLE debugging and dump infrastructure.

## Important APIs/Data Structures
Primary entry points are:
- `print_gimple_stmt`, `print_gimple_expr`, `print_gimple_seq`,
- `pp_gimple_stmt_1`,
- `gimple_dump_bb`, `gimple_dump_bb_for_graph`,
- `gimple_dump_bb_as_sarif_properties`,
- `dump_ssaname_info_to_file`,
- debug shims `debug_gimple_stmt`, `debug_gimple_seq`, and `debug`.

Internally, the file is organized as a large dispatcher plus specialized dumpers such as `dump_gimple_assign`, `dump_gimple_call`, `dump_gimple_cond`, `dump_gimple_phi`, OpenMP dumpers, EH dumpers, transaction/ASM dumpers, and CFG helpers like `dump_implicit_edges`.

## Control Flow
The central flow is:
1. Caller chooses statement, sequence, or basic block printing API.
2. The API initializes a `pretty_printer`.
3. `pp_gimple_stmt_1` emits optional metadata first: statement address, location, EH region, memory operands, alias/range info.
4. A large `switch` on `gimple_code` dispatches to a statement-specific dumper.
5. Basic-block dumpers layer PHIs, statements, histogram output, and implicit CFG edges around that statement printer.
6. Graph and SARIF entry points reuse the same statement formatting but adapt the output transport.

Flags such as `TDF_RAW`, `TDF_GIMPLE`, `TDF_ALIAS`, `TDF_VOPS`, `TDF_LINENO`, and `TDF_RHS_ONLY` control both structure and verbosity.

## Dependencies
This file depends on nearly every subsystem whose state may be worth printing: core GIMPLE/tree APIs, prediction annotations, alias info, value ranges, CFG and loop data, value profiling, transactional memory, OpenMP/OpenACC IR, JSON/SARIF support, and dump infrastructure.

## Integration Points
It integrates with:
- all debugging and dump passes that need readable GIMPLE,
- CFG graph generation,
- diagnostics/SARIF emission,
- alias and range-query output,
- branch probability and profile-count rendering,
- OpenMP/OpenACC lowering and EH inspection through specialized dumpers.

## Risks
- New `gimple_code` values require printer updates; otherwise output falls back to the generic “unknown statement” path.
- There is some duplicated logic between normal basic-block dumping, graph dumping, and SARIF dumping, especially for implicit edges.
- Formatting correctness depends heavily on dump flags; subtle combinations can expose rarely tested paths.
- Output routines assume IR invariants such as valid CFG edges, consistent PHI arguments, and available labels.

## Test/Build Signals
The file uses `GIMPLE_CHECK`, `gcc_assert`, and checking-only assertions extensively. Good validation should cover raw vs non-raw dumps, CFG edge probabilities, PHI formatting, alias/range annotations, OpenMP/OpenACC forms, transaction/ASM printing, graph output, and SARIF property generation.
