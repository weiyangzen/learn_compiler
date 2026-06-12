# Research: sources/gcc/gcc/config/h8300/genmova.sh

## Purpose
This shell generator emits `mova.md`, a machine-description fragment containing H8SX `mova` instruction patterns for indexed address arithmetic, zero-extension forms, and multiply/shift-based addressing combinations.

## Important APIs/Data Structures
- Shell loops over:
  - source/index modes `QI`, `HI`
  - destination modes `QI`, `HI`, `SI`
  - shift forms `1`, `2`
  - canonical forms `mult`, `ashift`
- Generated RTL constructs include `define_insn` patterns using:
  - `plus`
  - `zero_extend`
  - `mult`
  - `ashift`
  - `and`
- Key generated attributes:
  - predicates such as `h8300_dst_operand`, `register_operand`, `memory_operand`
  - condition `TARGET_H8300SX`
  - `set_attr "length_table"` values `mova` and `mova_zero`

## Control Flow
- The script first prints a generated-file banner.
- For each allowed source mode, it chooses the assembly operand syntax (`%X1.b` or `%T1.w`) and a reusable match-operand fragment.
- For each destination mode, it optionally emits zero-extend-plus patterns when the destination is wider than the source.
- For each shift amount, it derives instruction suffixes, multiplication factors, and masks of live bits.
- For both `mult` and `ashift` canonical forms, it emits:
  - direct multiply-add or shift-add patterns when source and destination sizes match
  - zero-extend forms for wider destinations
  - masked `and` forms matching either paradoxical memory subregs or register operands, to cover combine's alternate canonicalizations.

## Dependencies
- Requires a POSIX shell and here-doc output.
- Assumes GCC MD predicates and attributes such as `h8300_dst_operand`, `TARGET_H8300SX`, and `length_table` consumers exist elsewhere in the H8 backend.
- Designed to generate a `.md` fragment consumed by GCC's machine-description build.

## Integration Points
- Feeds the H8SX backend's instruction recognizer and length tables through the generated `mova.md`.
- Encodes knowledge of combine/reload canonical forms so the generated patterns match real RTL produced by optimization passes.

## Risks
- This is pattern-generation code, so small textual mistakes can create many broken `define_insn` entries at once.
- The script relies on GCC internal canonicalization behavior; if combine starts preferring different RTL shapes, coverage gaps may appear.
- Memory-subreg matching is intentionally delicate and order-sensitive, as the comments note regarding `register_operand` accepting mem subregs before reload.

## Test/Build Signals
- Build-time MD generation/validation is the first signal.
- H8SX code-generation tests for indexed addressing, shifts, and zero-extension addressing patterns are needed to confirm the generated patterns are actually selected.
