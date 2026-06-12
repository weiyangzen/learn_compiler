# Research: sources/gcc/gcc/analyzer/region-model-asm.cc

## Purpose
`region-model-asm.cc` implements the analyzer's heuristic handling of inline assembly. The goal is to reduce false positives around asm-heavy code without having to understand individual asm templates.

## Important APIs/data structures
- `deterministic_p(const gasm*)`: classifies asm statements as deterministic or not.
- `region_model::on_asm_stmt`: main execution hook for inline asm.
- Local working sets:
  - copied vectors of asm outputs, inputs, and constraints,
  - `reachable_regions` to find mutable base regions reachable from inputs,
  - `output_regions` and `input_svals` for per-operand processing.

## Control flow
- `deterministic_p` treats volatile asm with no inputs as nondeterministic and otherwise assumes outputs are functions of inputs.
- `on_asm_stmt` proceeds roughly as:
  1. collect output/input trees and constraint strings,
  2. seed reachability with outputs and then walk input svalues into `reachable_regions`,
  3. parse output and input constraints, aborting on parser failure,
  4. check inputs for poison,
  5. log reachability,
  6. clobber mutable reachable base regions rather than using the more aggressive unknown-call policy,
  7. synthesize output values and mark writes so uninitialized-value diagnostics do not fire spuriously,
  8. preserve deterministic behavior for suitable asm by making repeated executions with the same inputs consistent.

## Dependencies
- Analyzer region/state machinery: `region-model.h`, `store.h`, `region-model-reachability.h`, `program-point.h`.
- GCC asm parsing helpers via `stmt.h` and constraint parsers used by expand/codegen paths.
- Analyzer logging.

## Integration points
- Called from statement execution through the region model's `on_stmt_pre` pipeline when a `GIMPLE_ASM` is encountered.
- Interacts with poison checking, reachable-region discovery, and store updates, so it affects both value initialization and alias/escape precision.
- The deterministic/non-deterministic distinction directly affects path stability for repeated asm invocations.

## Risks
- The whole file is heuristic by design; it trades semantic completeness for reduced false positives on real-world asm-heavy code such as the Linux kernel.
- Constraint parsing failures currently lead to `gcc_unreachable`, so malformed or unsupported constraint patterns are not recoverable here.
- The selective clobber policy is less aggressive than unknown-call handling, which is good for precision but raises the risk of missing some side effects.

## Test/build signals
- Built under `ENABLE_ANALYZER`.
- No local selftests in this file.
- The long motivating comment documents a concrete false-positive class the implementation is designed to avoid, which is a useful behavioral signal even without direct tests.
