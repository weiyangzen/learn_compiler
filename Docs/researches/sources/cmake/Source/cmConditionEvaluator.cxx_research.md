# Research: sources/cmake/Source/cmConditionEvaluator.cxx

## Purpose
Implements evaluation of `if()`-style CMake conditions. The file parses already-expanded command arguments, reduces them by precedence level, queries the makefile and filesystem for predicates, applies policy-sensitive operators, and returns a final boolean plus error status.

## Important APIs And Data Structures
`cmConditionEvaluator::IsTrue()` is the top-level API. `cmArgumentList`, a `std::list<cmExpandedCommandArgument>`, is the central mutable reduction structure; its iterator helpers and `ReduceOneArg`/`ReduceTwoArgs` methods support in-place expression folding. Keyword constants cover predicates and operators such as `EXISTS`, `DEFINED`, `MATCHES`, `IN_LIST`, `PATH_EQUAL`, `AND`, and `OR`. `Policy139Status` caches `CMP0139` because `PATH_EQUAL` changes meaning under that policy.

## Control Flow
`IsTrue()` handles the empty-expression case, copies arguments into `cmArgumentList`, and repeatedly applies five precedence passes until no further reduction happens at each level. `HandleLevel0()` recursively evaluates parenthesized subexpressions. `HandleLevel1()` handles unary predicates such as filesystem checks, command existence, target existence, and `DEFINED`, including `ENV{}` and `CACHE{}` forms. `HandleLevel2()` performs regex matching, numeric comparisons, string comparisons, version comparisons, file timestamp comparison, `IN_LIST`, and policy-gated `PATH_EQUAL`. `HandleLevel3()` reduces `NOT`, and `HandleLevel4()` reduces `AND`/`OR`.

Value resolution is intentionally nuanced. `GetDefinitionIfUnquoted()` prevents quoted arguments from becoming variable references, `GetVariableOrString()` falls back to literal strings, and `GetBooleanValue()` interprets CMake on/off constants, numeric text, and then variable definitions.

## Dependencies
The evaluator depends on `cmExpandedCommandArgument`, `cmMakefile`, `cmPolicies`, `cmSystemTools`, `cmList`, `cmCMakePath`, `cmsys::RegularExpression`, and C standard parsing functions like `std::strtod` and `std::sscanf`. `cmState` is used to query defined commands from the makefile state.

## Integration Points
This file is the semantic core used by commands that need CMake condition evaluation, notably `if()` and `elseif()` style logic. It consumes makefile definitions, cache entries, environment variables, tests, targets, commands, and policy state. It also writes regex match results back into the makefile through `ClearMatches()` and `StoreMatches()`, which affects later use of `CMAKE_MATCH_<n>` variables.

## Risks
Behavior depends on quoting, variable expansion timing, and policy state, so small parser changes can be user-visible. The reducer uses repeated passes over a mutable list; precedence bugs would show up as mis-evaluated expressions rather than compile errors. `PATH_EQUAL` is deliberately policy-sensitive, and the warning path leaves old behavior in place when `CMP0139` is unset.

## Test/Build Signals
There are explicit fatal-error paths for mismatched parentheses, regex compilation failure, and leftover unknown arguments after reduction. Policy-warning emission for `CMP0139` is another observable runtime signal. The staged reducer design also makes precedence behavior testable with focused condition cases.
