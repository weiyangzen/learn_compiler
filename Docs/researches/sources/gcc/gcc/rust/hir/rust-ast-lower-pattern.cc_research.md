# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-pattern.cc

## Purpose
This file lowers AST pattern syntax into HIR patterns, including destructuring, references, slices, tuples, ranges, and or-patterns.

## Important APIs/Data Structures
`ASTLoweringPattern::translate` is the entry point. Visitors cover identifier, path, tuple-struct, struct, wildcard, tuple, literal, range, grouped, reference, slice, and alternative patterns. The file builds HIR pattern nodes plus nested `HIR::StructPatternField`, `HIR::TupleStructItems`, `HIR::TuplePatternItems`, and `HIR::SlicePatternItems`.

## Control Flow
Lowering is recursive and mapping-heavy. Each pattern node gets a `NodeMapping`, child patterns are lowered first, then assembled into the corresponding HIR pattern. Struct-pattern lowering also registers reverse mappings and locations for each pattern field node. Grouped patterns simply recurse into their inner pattern while clearing the `is_let_top_level` restriction, and top-level `let` or-patterns are diagnosed after lowering to a `HIR::AltPattern`.

## Dependencies
The implementation depends on expression-path lowering for path patterns and on the shared base helpers for tuple/slice/range/literal pattern support.

## Integration Points
Pattern lowering is used by let statements, function parameters, trait and impl methods, match cases, and any other AST constructs that embed patterns. Its output feeds later pattern analysis and type checking.

## Risks
The file carries semantic constraints in addition to structural lowering, notably the error for top-level or-patterns in `let` bindings. Reference and borrow-like pattern forms synthesize extra nodes for double references. Struct-field mapping is inserted eagerly, so malformed field sequences could still partially populate global mappings.

## Test/Build Signals
Pattern-focused tests for destructuring, ranges, slice rest patterns, tuple-struct patterns, identifier subpatterns, and illegal top-level or-patterns are the clearest signals. Mapping-sensitive diagnostics also depend on the field registration logic here.
