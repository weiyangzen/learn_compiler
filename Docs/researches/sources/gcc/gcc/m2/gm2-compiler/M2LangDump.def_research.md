# Research: sources/gcc/gcc/m2/gm2-compiler/M2LangDump.def

## Purpose
This module defines the language-dump support used by `-flang-dump`, including filtered selection of symbols or GCC trees and management of quad/decl dump files.

## Important APIs/Data Structures
The API includes filter predicates (`IsDumpRequiredTree`, `IsDumpRequired`), filename-template builders (`MakeQuadTemplate`, `MakeGimpleTemplate`), dump-file access (`GetDumpFile`), and lifecycle procedures for quad and decl dump outputs (`CreateDumpQuad`, `CloseDumpQuad`, `CreateDumpDecl`, `CloseDumpDecl`). It depends on `tree`, `String`, and `FIO.File`.

## Control Flow
Callers decide whether a symbol or tree should be dumped based on default policy and optional filters, build an output filename template, create the relevant dump file, write through `GetDumpFile`, and close it when done. The comments describe a fairly rich symbol filter grammar spanning decl names, qualified scopes, and filename-plus-scope forms.

## Dependencies
It imports GCC `tree`, `DynamicStrings.String`, and `FIO.File`.

## Integration Points
This module supports developer-facing introspection around declaration and GIMPLE/tree generation. It likely works with `M2GCCDeclare` watch-list features and codegen passes that want selective dumps rather than all-or-nothing tracing.

## Risks
Filtering logic is the main risk because users can identify symbols in multiple syntactic forms. Dump-file lifecycle is also stateful; forgetting to close or mismatching quad/decl modes would corrupt diagnostic output rather than compilation.

## Test/Build Signals
Good signals are correct filter matching, deterministic dump filename templates, and valid output files for both quad and decl dumps. Build issues could arise if GCC tree printing or file abstractions change.
