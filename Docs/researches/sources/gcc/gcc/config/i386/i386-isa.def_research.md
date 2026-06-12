# Research: sources/gcc/gcc/config/i386/i386-isa.def

## Purpose
This `.def` file is the master feature list for x86 processor-table alias flags. It enumerates the ISA and microarchitecture capability names that other backend code expands through the `DEF_PTA(...)` macro mechanism, covering legacy SIMD, AVX/AVX-512, AMX, APX, and newer x86 extensions (lines 20-128).

## Important APIs/Data Structures
- The only direct API is the repeated `DEF_PTA(NAME)` macro invocation pattern.
- The file’s substantive data structure is the ordered feature catalog itself. Examples include baseline flags like `SSE`, `SSE2`, `AVX`, and `BMI2`, plus newer entries such as `AMX_FP8`, `AVX10_2`, `APX_F`, `USER_MSR`, and `AVX512BMM`.
- Because the same file can be included under different macro definitions, it serves as a single source of truth for multiple generated enums, bit positions, lookup tables, or parser tables elsewhere in the backend.

## Control Flow
- There is no runtime control flow in the file.
- Build-time/preprocessor control flow is the key mechanism: another source file defines `DEF_PTA`, includes this file, and thereby materializes a feature-specific artifact.
- The order of entries matters indirectly because consumers commonly use `.def` files to assign stable indices or generate synchronized tables.

## Dependencies
- The file depends entirely on external macro context. Without a prior `#define DEF_PTA(...)`, it is not meaningful C/C++ on its own.
- It is coupled to all code that parses, stores, compares, or emits target feature sets for x86 CPUs and function multiversioning.
- The feature names must stay aligned with any string parsers, builtin-version dispatch logic, and processor alias tables elsewhere in the i386 backend.

## Integration Points
- Likely used to generate target-feature enums/bitmasks and processor alias metadata for x86 CPU tuning and ISA selection.
- Feeds feature-aware logic such as `target("...")` parsing, processor defaults, multiversioning priority decisions, and command-line feature enablement.
- The presence of recent extensions shows it is also part of ongoing backend capability growth; adding a feature here is one step in enabling it across parsing, codegen, and dispatch.

## Risks
- Reordering or removing entries can break consumers that depend on stable generated ordering or bit assignments.
- Adding a new `DEF_PTA` name without updating all downstream parsers and semantics can create half-wired features that parse but do not behave correctly.
- Because the file is macro-driven, mistakes often surface far from the source inclusion site, making debugging harder than with ordinary declarations.

## Test/Build Signals
- Build failures usually appear in the includer, not here: missing macro definitions, mismatched table sizes, or duplicate/unknown feature handling will surface when generated structures are compiled.
- Regression signals should come from x86 option parsing tests, CPU alias tests, and multiversioning/feature-detection tests that exercise these names as user-visible feature strings.
- The file’s breadth, including current extensions such as `AVX10_*`, `APX_F`, and AMX variants, is a signal that compatibility tests need to cover both old and newly added feature names.
