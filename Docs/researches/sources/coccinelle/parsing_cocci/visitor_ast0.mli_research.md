# Research: sources/coccinelle/parsing_cocci/visitor_ast0.mli

## Purpose
Declares the public visitor-construction API for AST0 traversal. The interface exposes a configurable way to build analyzers, rebuilders, and combined passes without exposing the implementation details of the recursive walk.

## Important APIs/Data Structures
Defines polymorphic callback wrappers `cmcodefn`, `cdonothingfn`, `rmcodefn`, `rdonothingfn`, `crmcodefn`, and `crdonothingfn`. Exposes six builders: `combiner`, `combiner_default`, `rebuilder`, `rebuilder_default`, `combiner_rebuilder`, and `combiner_rebuilder_default`, each parameterized by optional hooks for mcode, dots nodes, and major AST categories.

## Control Flow
Control flow is indirect: callers assemble a visitor by passing handlers, and the resulting record from `Visitor_ast0_types` drives recursion when invoked on AST nodes. The `_default` variants reduce required arguments by supplying identity or pass-through behavior.

## Dependencies
References `Ast_cocci`, `Ast0_cocci`, and `Visitor_ast0_types` extensively in its types. The interface shape is therefore tightly coupled to those modules' type definitions.

## Integration Points
This is the contract consumed by any module that needs generic traversal over parsed semantic patches. It also defines the shape that `visitor_ast0.ml` must continue to implement.

## Risks
The signature is large and highly polymorphic, so interface drift is costly and hard to review. Even small AST type changes cascade across many optional parameters and record fields.

## Test/Build Signals
Primary signal is interface/implementation consistency during compilation. Downstream callers exercising optional hook combinations provide the main behavioral validation.
