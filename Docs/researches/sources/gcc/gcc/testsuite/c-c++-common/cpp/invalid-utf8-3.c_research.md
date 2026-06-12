# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/invalid-utf8-3.c

## Purpose
This requested source path does not exist in the current checkout, so the report documents the missing-artifact condition instead of source semantics. The listed work item still needs one report at the path-aligned destination, and this file preserves that one-to-one contract.

## Important APIs/Data Structures
There are no analyzable declarations or data structures at `sources/gcc/gcc/testsuite/c-c++-common/cpp/invalid-utf8-3.c` because the source file is absent. The adjacent directory contains similarly named UTF-8 warning tests, which suggests the listed path may be a naming mismatch rather than a removed feature.

## Control Flow
No control flow can be inspected because GCC has no source text to preprocess or compile at this path. In practical terms, the only flow here is that any harness trying to open the file would fail before front-end parsing begins.

## Dependencies
The direct dependency is the filesystem entry `sources/gcc/gcc/testsuite/c-c++-common/cpp/invalid-utf8-3.c` itself, and that dependency is currently unsatisfied. Any DejaGnu metadata, includes, pragmas, or builtin usage that would normally live in the file are therefore unavailable.

## Integration Points
This path integrates with the research pipeline through the required output contract `Docs/researches/<source_path>_research.md`. It would integrate with the GCC testsuite only after the missing source is corrected or the work-item path is updated to the actual file name.

## Risks
The main risk is silent scope skew: downstream tooling may think the file was researched even though the underlying source is missing from the checkout. There is also a naming-risk because nearby files use the `Winvalid-utf8-*` prefix, so the work item may be pointing at the wrong basename.

## Test/Build Signals
Build signal is negative in the current tree: attempting to compile or preprocess this exact path would fail at file-open time rather than at a semantic test assertion. The research signal is that the report exists, but it records a missing input rather than a validated GCC behavior.
