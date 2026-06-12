# Research: sources/cmake/Source/cmList.cxx

## Purpose
Implements the bulk of CMake's semicolon-list manipulation library, including slicing, filtering, sorting, transformation, insertion/removal, and helper adapters for user-defined predicate/apply functions.

## Important APIs/Data Structures
- Core mutators include `sublist`, `find`, `remove_duplicates`, `filter`, `sort`, `transform`, `append`, `prepend`, `GetItems`, `RemoveItems`, and `Insert`.
- Internal helpers `PredicateEvaluator` and `ComparatorEvaluator` execute user-defined CMake functions and convert outputs into boolean/comparison results.
- A large transform subsystem defines selector types (`AT`, `FOR`, `REGEX`, `PREDICATE`) and action types (`APPEND`, `PREPEND`, `TOUPPER`, `TOLOWER`, `STRIP`, `GENEX_STRIP`, `REPLACE`, `APPLY`).
- `TransformConfigure` and the static descriptor set validate action arity and create the proper action implementation.

## Control Flow
Simple operations act directly on the internal `Values` vector. More advanced paths build helper functors that call back into the CMake language, validate user functions are real functions rather than macros, and throw `transform_error` or `std::invalid_argument` on misuse. Transform operations first construct or validate a selector, configure an action object, then walk selected list entries and rewrite them in place. Raw string insertion handles escaped semicolons and square-bracket nesting to preserve CMake list semantics.

## Dependencies
Depends on `cmList.h`, `cmExecutionStatus`, `cmMakefile`, `cmGeneratorExpression`, `cmStringReplaceHelper`, `cmsys::RegularExpression`, `cmState`, `cmAlgorithms`, and several string/range helpers.

## Integration Points
This file is shared utility infrastructure for many CMake commands. Its function-callback paths integrate tightly with the command execution engine and backtrace machinery.

## Risks
Behavior is semicolon- and bracket-sensitive, so edge cases around escaping are significant. The transform/apply/predicate paths execute user functions and therefore can fail dynamically or recursively. The static action descriptor registry is intentionally bypassed for `APPLY` when a local instance is needed to avoid shared-state clobbering.

## Test/Build Signals
Coverage should include escaping and nested-bracket insertion rules, regex and predicate filters, custom comparator sorts, selector range validation, transform action arity errors, recursive `APPLY` safety, negative index handling, and duplicate-removal behavior.
