# Research: sources/gcc/gcc/gimple-pretty-print.h

## Purpose
This header declares the public pretty-printing API for GIMPLE. It is the stable front door for code that wants to dump statements, sequences, basic blocks, SSA-name metadata, or structured block output without depending on the implementation details in `gimple-pretty-print.cc`.

## Important APIs/Data Structures
The main declarations are:
- `print_gimple_stmt`, `print_gimple_expr`, `print_gimple_seq`,
- `pp_gimple_stmt_1`,
- `gimple_dump_bb`, `gimple_dump_bb_for_graph`,
- `gimple_dump_bb_as_sarif_properties`,
- `dump_ssaname_info_to_file`,
- debugging helpers `debug_gimple_stmt`, `debug_gimple_seq`, and `debug`,
- `percent_G_format`, which supports custom `%G` diagnostic formatting.

It also forward-declares `diagnostics::sarif_builder` and `json::object`, showing that GIMPLE dumping is used beyond plain text streams.

## Control Flow
The header itself contains no runtime logic. Conceptually it exposes three layers of output:
- single-statement/sequence printing,
- basic-block and graph-oriented dumping,
- SARIF/diagnostic integration.

`pp_gimple_stmt_1` is the low-level primitive; the others are progressively more specialized wrappers.

## Dependencies
The only direct include is `tree-pretty-print.h`, which keeps the interface lightweight while reusing GCC’s core pretty-printer types and dump flags. Other dependencies are forward-declared where possible.

## Integration Points
Any pass, debug helper, or diagnostic path that needs textual GIMPLE uses this interface. The SARIF declaration is an important integration point: the same printing layer is reused for machine-consumable diagnostic payloads, not just developer dumps.

## Risks
- This header is thin, so API drift between declaration and implementation would be caught only at compile/link time.
- The surface mixes human-facing and machine-facing entry points, which keeps it convenient but broad.
- `pp_gimple_stmt_1` exposes a low-level primitive that callers can misuse if they bypass higher-level helpers and fail to manage `pretty_printer` state correctly.

## Test/Build Signals
The interface is validated indirectly through every subsystem that prints GIMPLE. Important signals are successful compilation of dump callers, correct linkage of SARIF helpers, and end-to-end dump tests that exercise statement, sequence, and basic-block output with representative `dump_flags_t` combinations.
