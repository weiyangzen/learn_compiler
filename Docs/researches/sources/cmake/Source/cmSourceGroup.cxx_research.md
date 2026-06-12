# Research: sources/cmake/Source/cmSourceGroup.cxx

## Purpose
Implements source-group storage and lookup used by generators to organize source files into IDE/project folder groupings.

## Important APIs/data structures
Core APIs include regex assignment, generator-expression resolution, explicit file addition, child-group management, recursive matching helpers, and the static `FindSourceGroup`. `cmSourceGroupFiles` maps groups to associated `cmSourceFile` pointers.

## Control flow
Construction initializes the group name, regex, and full hierarchical name. `ResolveGenex` rewrites explicitly listed files by evaluating generator expressions and then recurses into children. Matching prefers explicit file membership via `MatchChildrenFiles`; if none match, regex matching is tried recursively with later groups winning because `FindSourceGroup` iterates the top-level group vector in reverse order.

## Dependencies
Uses `cmsys::RegularExpression`, `cmGeneratorExpression`, `cmStringAlgorithms`, and standard ownership containers.

## Integration points
This class is filled by `source_group()` command handling and consumed later by local generators that need IDE-style source organization.

## Risks
Group precedence depends on reverse iteration order and explicit-file matching before regex matching, so changes in traversal order are behaviorally significant. `ResolveGenex` mutates stored file names in place per configuration, which means callers must understand when it is safe to evaluate generator expressions.

## Test/build signals
Important coverage areas are explicit-file precedence, regex fallback, child-group recursion, reverse-order precedence, and generator-expression resolution.
