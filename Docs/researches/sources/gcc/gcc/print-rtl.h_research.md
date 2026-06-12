# Research: sources/gcc/gcc/print-rtl.h

## Purpose

`print-rtl.h` declares the public RTL printing surface used across GCC. It exposes both the classic recursive RTL dumper and the slimmer pretty-printer API, and it also defines the optional reuse-tracking mechanism needed to preserve pointer-identity when round-tripping dumped RTL.

Unlike `print-rtl.cc`, this header is mostly about interface shape and data ownership rather than algorithmic implementation.

## Important APIs And Data Structures

- `class rtx_writer`: stateful printer class for dumping `rtx` objects to `FILE *`.
  - Constructor parameters expose indentation, simple-vs-full mode, compact mode, and optional `rtx_reuse_manager`.
  - Public entry points are `print_rtx`, `print_rtl`, `print_rtl_single_with_indent`, and `finish_directive`.
  - Private helpers reflect GCC RTL operand encoding conventions: `print_rtx_operand_code_0`, `_e`, `_E_and_V`, `_i`, `_L`, `_r`, `_u`, plus generic `print_rtx_operand` and `operand_has_default_value_p`.
- `class rtx_reuse_manager`:
  - `preprocess` performs the first pass over RTL trees.
  - `has_reuse_id`, `seen_def_p`, and `set_seen_def` support second-pass emission.
  - Internally it stores occurrence counts, assigned reuse IDs, a bitmap of already-emitted definitions, and `m_next_id`.
- Free functions:
  - Classic dump surface: `print_rtl`, `print_rtx_insn_vec`, `print_rtx_function`.
  - Slim dump surface: `dump_value_slim`, `dump_insn_slim`, `dump_rtl_slim`, `print_value`, `print_pattern`, `print_insn`, `print_insn_with_notes`, `str_pattern_slim`.
  - CFG/diagnostics adapters: `rtl_dump_bb_for_graph`, `rtl_dump_bb_as_sarif_properties`.

Notable state documented directly in comments:

- Compact dumps omit some links and normalize register numbering.
- Reuse-aware dumping introduces `N|` definitions and `(reuse_rtx N)` references for pointer-equality-sensitive RTL nodes such as `SCRATCH`.

## Control Flow

- The header documents a two-phase reuse flow:
  - First pass: `rtx_reuse_manager::preprocess` scans top-level RTL and descendants to find nodes reused more than once.
  - Second pass: `rtx_writer` consults the manager while printing and either emits a definition marker or a `reuse_rtx` reference.
- Ordinary callers can skip reuse support entirely and use the free `print_rtl`/slim-printer wrappers for direct dumping.
- For clients using the class directly, control flows through `rtx_writer` public entry points and then into operand-format-specific helpers in the implementation file.

## Dependencies

- The header depends on `bitmap.h` in compiler builds because `rtx_reuse_manager` uses bitmap-backed definition tracking.
- It forward-declares `diagnostics::sarif_builder`, `json::object`, and `rtx_reuse_manager` to keep dependencies narrower at the interface level.
- It assumes core GCC types such as `FILE`, `const_rtx`, `rtx_insn`, `vec`, `pretty_printer`, `basic_block`, and `function` are already available through surrounding includes in consumers.

## Integration Points

- Any GCC pass that wants textual RTL dumps can include this header and use either the free functions or `rtx_writer`.
- Debug facilities and dump infrastructure consume the slim-printer declarations.
- SARIF/CFG visualization code uses the graph and property dump declarations.
- `print-tree.cc` is a direct integrator because it invokes RTL printing when tree nodes carry RTL payloads.

## Risks

- The header exposes many GCC-internal types without including all of their defining headers; this keeps compile costs down but makes include-order assumptions important.
- `rtx_writer` and `rtx_reuse_manager` encode nuanced dump contracts. External users can misuse them by enabling reuse support without performing the documented preprocess pass.
- The compact-dump behavior is intentionally lossy in some dimensions, so consumers that infer semantic equivalence from compact text may over-assume.
- `#ifndef GENERATOR_FILE` splits the available fields and APIs between generator and compiler builds; callers must respect that configuration boundary.

## Test/Build Signals

- The `#ifndef GENERATOR_FILE` guards show this interface is compiled in multiple build contexts and therefore must remain configuration-safe.
- The detailed block comment for `rtx_reuse_manager` acts as a behavioral contract for any code that depends on dump/load round-tripping.
- No tests are declared here, but the presence of multiple public dump entry points and SARIF/graph integration suggests output compatibility is important to downstream debugging and tooling.
