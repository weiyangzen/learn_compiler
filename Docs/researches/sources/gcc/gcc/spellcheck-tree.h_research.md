# Research: sources/gcc/gcc/spellcheck-tree.h

## Purpose
Declares the tree-oriented spellchecking entry points and specializes the generic edit-distance traits for GCC identifiers.

## Important APIs/Data Structures
- Declares `get_edit_distance(tree, tree)` and `find_closest_identifier(tree, const auto_vec<tree> *)`.
- Specializes `edit_distance_traits<tree>` with `get_length` and `get_string` implementations based on `IDENTIFIER_LENGTH` and `IDENTIFIER_POINTER`.

## Control Flow
This header contains no algorithmic control flow beyond the tiny trait accessors. Those accessors assert `IDENTIFIER_NODE` and expose identifier bytes to the template machinery in `spellcheck.h`.

## Dependencies
Includes `spellcheck.h` and expects tree-related macros and types to be available through the including translation unit.

## Integration Points
The specialization is what makes `best_match<tree, tree>` work in `spellcheck-tree.cc`. Any GCC code that wants identifier suggestions includes this header instead of re-implementing tree-to-string extraction.

## Risks
The contract is narrow: only identifier trees are valid. Because this is a traits specialization, subtle ODR or include-order mistakes would be dangerous, but the file is structured as the canonical GCC specialization point.

## Test/Build Signals
There are no standalone tests in the header. Its behavior is exercised indirectly by `spellcheck-tree.cc` selftests and any compiler diagnostics that instantiate `best_match<tree, tree>`.
