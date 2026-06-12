# Research: sources/gcc/contrib/mdcompact/mdcompact.el

## Purpose
Provides an Emacs-based refactoring tool that converts multi-choice GCC machine-description patterns into a more compact syntax, either at point, across a buffer, or across a directory tree.

## Important APIs/Data Structures
Defines regexes such as `mdcomp-constr-rx` and `mdcomp-attr-rx`, plus `mdcomp-operand` and `mdcomp-attr` structs for parsed constraints and attributes. Key entry points are `mdcomp-run-at-point`, `mdcomp-run-buffer`, `mdcomp-run-directory`, and `mdcomp-batch-run-directory`.

## Control Flow
The transformer parses and deletes operand constraints and `set_attr` blocks, narrows to the surrounding MD form, rewrites quoted assembler templates, injects compact constraint and attribute annotations, aligns generated columns, and restores the assembly alternatives. Buffer and directory commands simply iterate that per-pattern conversion logic.

## Dependencies
Requires Emacs 29, `cl-lib`, and `rx`. It also relies on editor primitives like narrowing, `forward-sexp`, regexp replacement, and alignment commands.

## Integration Points
Integrates with GCC backend maintenance, especially for bulk cleanup of `.md` files. The batch command enables shell-driven tree rewrites from the GCC checkout root.

## Risks
The parser is intentionally pattern-specific rather than a full MD grammar, so unexpected formatting or uncommon constructs can trigger the error path and leave forms unchanged. Because directory mode rewrites files in place, mistakes can affect many backend files quickly.

## Test/Build Signals
Its companion `mdcompact-testsuite.el` provides fixture-based ERT coverage. Interactive messages such as `Converted:` or `Skipping convertion for:` also expose per-pattern success or fallback during manual runs.
