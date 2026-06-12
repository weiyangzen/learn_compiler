# Research: sources/cargo/crates/rustfix/tests/everything/multiple-solutions.rs

## Purpose
Source fixture with grouped imports where only one imported type is used. It triggers a warning that should yield a multipart automatic cleanup.

## Important APIs/Data Structures
The significant line is `use std::collections::{HashMap, HashSet, VecDeque};` combined with `let _: HashSet<()>;` in `main`. That contrast defines the unused-import set.

## Control Flow
Compiled by the harness to emit warning JSON, then passed through rustfix to remove only the unused items and separators.

## Dependencies
Paired with the corresponding `.json` and `.fixed.rs` files.

## Integration Points
Expands test coverage beyond one-span replacements by requiring coordinated removals from a single line.

## Risks
Import formatting is punctuation-sensitive, so any failure in ordering or conflict handling would leave malformed code. Compiler lints also sometimes change the exact set of deletion spans they emit.

## Test/Build Signals
Success is defined by matching `multiple-solutions.fixed.rs` and recompiling that fixed source without errors.
