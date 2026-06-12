# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-dump.h

## Purpose
- Declares the BIR pretty-printer used to render borrow-check IR in a MIR-like textual form.
- Defines the dumper's state needed for CFG folding, place remapping, and per-statement rendering.

## Important APIs/Data Structures
- `Dump` inherits from `Visitor`.
- Core members are the output stream, the target `Function`, the function name, `bb_fold_map`, `place_map`, and per-statement tracking fields `statement_place`, `statement_bb`, and `bb_terminated`.
- Public API is `go(bool enable_simplify_cfg = false)`.
- Protected visitor methods cover statements, places, move-places, borrow expressions, initializer expressions, calls, operators, assignments, and scope printing.

## Control Flow
- The dumper is structured as a stateful visitor over a `Function`.
- `go()` orchestrates dumping, while the visitor methods define how each IR component is rendered.
- Internal state tracks which basic block and statement are currently being printed so terminators and successors can be formatted correctly.

## Dependencies
- Includes `rust-system.h`, `rust-bir-place.h`, `rust-bir-visitor.h`, and `rust-bir.h`.
- Depends on the BIR visitor hierarchy and index-vector utilities used for remapping.

## Integration Points
- Used after BIR construction and before or alongside fact collection to inspect lowered functions.
- Must stay aligned with the BIR expression and statement kinds emitted by the builders and consumed by later passes.

## Risks
- Any new BIR expression or statement kind requires corresponding visitor support here, or dumps will become incomplete or wrong.
- The dumper owns presentation-layer normalization state such as CFG folding maps; mistakes there can hide or distort actual IR structure during debugging.

## Test/Build Signals
- Header-level compile failures are a good early warning that the BIR visitor interface changed.
- The small API surface suggests this component is intentionally a debugging utility rather than part of core analysis semantics, but it still must track IR evolution closely.
