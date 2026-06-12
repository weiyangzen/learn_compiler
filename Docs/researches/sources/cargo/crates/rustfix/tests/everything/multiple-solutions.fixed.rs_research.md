# Research: sources/cargo/crates/rustfix/tests/everything/multiple-solutions.fixed.rs

## Purpose
Expected fixed output for an unused-import warning that is resolved by removing multiple disjoint pieces of the same `use` list. It demonstrates that rustfix can apply multipart edits that together leave syntactically valid code.

## Important APIs/Data Structures
The final source keeps only `HashSet` in `use std::collections::HashSet;`. The relevant structure is the normalized import path after deleting `HashMap`, `VecDeque`, and adjacent punctuation.

## Control Flow
Runtime behavior is trivial. The file exists as a golden output and compile target for the multipart replacement case.

## Dependencies
Paired with `multiple-solutions.rs` and its recorded diagnostic JSON.

## Integration Points
Exercises `Solution { replacements: Vec<Replacement> }` rather than a single replacement, making it a direct consumer of rustfix's batch-apply semantics.

## Risks
Multipart source edits are sensitive to order and punctuation. If one subreplacement is missed or conflicts, the resulting import can become syntactically invalid.

## Test/Build Signals
The roundtrip harness validates that applying the warning's multipart help converges exactly to this file and that the result compiles.
