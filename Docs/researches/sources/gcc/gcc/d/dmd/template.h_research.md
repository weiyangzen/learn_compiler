# Research: sources/gcc/gcc/d/dmd/template.h

## Purpose
Defines the AST and helper APIs for D templates, template parameters, template instances, and template mixins.

## Important APIs/data structures
`Tuple` stores heterogenous template argument packs. `TemplateDeclaration` holds parameters, constraint, instance cache, overload links, one-member tracking, deprecation/literal/mixin flags, and instantiation backtrace state via `TemplatePrevious`. `TemplateParameter` and its concrete subclasses model type/value/alias/this/tuple parameters. `TemplateInstance` stores raw arguments, deduced argument storage, imported modules, aliasing, deferred work, enclosing/member ownership, and recursion markers. Namespace helpers expose semantic conversion and RootObject classification utilities.

## Control flow
Parsing creates declarations and instances, semantic analysis resolves parameter meaning with `tpsemantic`, instantiation populates `tdtypes`, `argsym`, `importedModules`, and caching fields, and later diagnostics/statistics can print instantiation traces or template stats.

## Dependencies
Depends on `arraytypes.h`, `dsymbol.h`, and `expression.h`, with forward declarations for scope, type, parameter, and identifier classes.

## Integration points
Strongly coupled to `scope.h` for speculative/full instantiation state, `visitor.h` for traversal, `mtype.h` for template-qualified types, and `expr.cc` for lowering template-related expressions and function literals.

## Risks
Template machinery stores both syntax and instantiated semantic state in the same objects, making recursion, caching, and speculative analysis tricky. The `previous` chain and `inuse` flags indicate explicit recursion-management hazards.

## Test/build signals
Signals include correct overload resolution, argument deduction, instance caching, mixin expansion, instantiation trace quality, and codegen triggering through `needsCodegen`.
