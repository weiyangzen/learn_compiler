# Research: sources/gcc/gcc/print-rtl.cc

## Purpose

`print-rtl.cc` is GCC's main RTL dumping and pretty-printing implementation. It serves two related roles:

- It emits the classic Lisp-like RTL dump format through `rtx_writer`, including full dumps, simplified dumps, compact dumps, and single-node printing.
- It also implements the "slim" RTL pretty-printer that renders instructions and patterns in a more assembly-like form for dumps, CFG graph labels, and SARIF properties.

The file is built in both generator and compiler configurations. The compiler build includes richer tree, CFG, diagnostics, and debug integrations, while the generator build keeps enough functionality for tools such as `gencodes`.

## Important APIs And Data Structures

- `const char *print_rtx_head`: global prefix inserted at the start of each emitted RTL item.
- `class rtx_writer`: central stateful printer with output stream, indentation, formatting mode flags, and optional reuse tracking.
- `rtx_writer::print_rtx`, `print_rtl`, `print_rtl_single_with_indent`: primary recursive and top-level dump entry points.
- `rtx_writer::print_rtx_operand_*`: operand-format-specific helpers for RTL field descriptors such as `0`, `e`, `E`, `V`, `i`, `L`, `r`, and `u`.
- `rtx_reuse_manager`: two-pass helper that detects reusable `rtx` nodes such as `SCRATCH`, `VALUE`, and `DEBUG_EXPR`, assigns reuse IDs, and lets dumps preserve pointer-identity using `(reuse_rtx N)` syntax.
- `print_rtl`, `print_rtl_single`, `print_simple_rtl`, `print_rtx_insn_vec`: public C-style wrappers around `rtx_writer`.
- `print_value`, `print_pattern`, `print_insn`, `print_insn_with_notes`: slim pretty-printer surface for values, patterns, and instructions.
- `dump_value_slim`, `dump_insn_slim`, `dump_rtl_slim`, `rtl_dump_bb_for_graph`, `rtl_dump_bb_as_sarif_properties`, `str_pattern_slim`: convenience adapters for files, DOT labels, SARIF JSON, and string extraction.

Key local state inside `rtx_writer`:

- `m_simple`: suppresses flags, modes, and some structural detail.
- `m_compact`: omits some links and renumbers registers in a canonicalized compact format.
- `m_sawclose`: tracks line breaking after recursive emissions.
- `m_in_call_function_usage`: suppresses some note-name formatting in specific contexts.
- `m_rtx_reuse_manager`: optional pointer-identity preservation support in compiler builds.

## Control Flow

- Construction starts with `rtx_writer`, which captures output mode and optional reuse manager.
- If reuse support is enabled, callers are expected to preprocess top-level RTL first through `rtx_reuse_manager::preprocess`; actual emission then consults `has_reuse_id`, `seen_def_p`, and `set_seen_def`.
- `rtx_writer::print_rtl` is the main top-level dispatcher. It distinguishes between instruction chains and single RTL expressions and emits each instruction in sequence using `NEXT_INSN`.
- `rtx_writer::print_rtx` performs recursive emission:
  - It handles `nil` and invalid codes defensively.
  - It emits code names, flags, modes, instruction UIDs, and special cases such as `VAR_LOCATION`.
  - It trims default trailing operands in compact mode via `operand_has_default_value_p`.
  - It iterates over operands and dispatches each field to an operand-code-specific helper.
  - It appends code-specific trailer details for objects like `MEM`, notes, jumps, and registers.
- The slim-printer half follows a separate path:
  - `print_exp` renders expression RTL using operator-like syntax or concise pseudo-function names.
  - `print_value` handles constants, labels, registers, memory references, symbols, and related value nodes.
  - `print_pattern` formats instruction bodies such as sets, parallels, calls, jumps, traps, and clobbers.
  - `print_insn` wraps that pattern logic for full instructions and handles note/debug insn cases.
  - `print_insn_with_notes` appends register-note lines after an instruction.
  - `dump_*_slim` and graph/SARIF helpers adapt the pretty-printer to concrete dump consumers.

## Dependencies

- Core RTL and target abstractions come from `rtl.h`, `tm.h`, `coretypes.h`, and `cfghooks.h`.
- Compiler-only printing enrichments depend on `tree.h`, `print-tree.h`, `tree-pretty-print.h`, `basic-block.h`, `cfg.h`, `function.h`, `predict.h`, `alias.h`, `cselib.h`, and `dwarf2out.h`.
- Pretty-printing infrastructure comes from `pretty-print.h`.
- Dump-control state comes from `dumpfile.h` and global flags like `dump_flags`, `flag_dump_unnumbered`, and `flag_dump_unnumbered_links`.
- SARIF emission uses `json.h`, `diagnostic.h`, and `custom-sarif-properties/cfg.h`.

## Integration Points

- Tree dumps call into this file when `print-tree.cc` needs to show `DECL_RTL` or `DECL_INCOMING_RTL`.
- RTL dump passes and debug helpers rely on `print_rtl`, `print_simple_rtl`, and the slim dump functions.
- CFG graph generation uses `rtl_dump_bb_for_graph`.
- diagnostics/SARIF export uses `rtl_dump_bb_as_sarif_properties`.
- Generator binaries depend on the reduced build path, so the `#ifdef GENERATOR_FILE` split is a real integration contract.

## Risks

- The file encodes many RTL-code-specific special cases. New RTL forms or operand formats can silently dump incorrectly if this file is not updated with matching formatting logic.
- Compact mode intentionally drops information such as some links and renumbers registers; consumers must not treat it as a lossless serialization unless they also account for the reuse-manager path and compact-mode semantics.
- `rtx_reuse_manager::preprocess` is required before accurate reuse-aware output; skipping that first pass loses pointer-identity reconstruction.
- Dump formatting depends on many global flags and external state, so outputs can vary significantly across build modes and dump configurations.
- The dual generator/compiler build increases the risk of accidental dependency drift if compiler-only headers or helpers leak into the generator path.

## Test/Build Signals

- The file is explicitly designed for two build modes via `#ifdef GENERATOR_FILE`, which is a strong build signal that both configurations must compile.
- There are many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` checks guarding invariants during debug/checking builds.
- Debug entry points such as `debug_rtx`, `debug_rtx_list`, `debug_rtx_range`, `debug_insn_slim`, and `debug_bb_slim` provide manual inspection hooks rather than self-contained tests.
- The slim-dump, DOT, and SARIF adapters show that formatting stability matters to downstream tooling, even though no file-local automated test harness is visible here.
