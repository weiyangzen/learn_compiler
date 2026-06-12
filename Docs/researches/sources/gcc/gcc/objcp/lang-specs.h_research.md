# Research: sources/gcc/gcc/objcp/lang-specs.h

## Purpose
This file contributes Objective-C++ driver specs to GCC’s `default_compilers` table. It maps Objective-C++ source/header suffixes to `cc1objplus` invocations and keeps the ObjC++ command pipeline aligned with the C++ spec behavior.

## Important APIs/Data Structures
- Table entries for suffixes and pseudo-languages:
- `".mm"` and `".M"` map to `@objective-c++`.
- `".mii"` maps to `@objective-c++-cpp-output`.
- Specs for `@objective-c++-header`, `@objective-c++`, `@objective-c++-cpp-output`, and deprecated `@objc++-cpp-output`.
- `CPLUSPLUS_CPP_SPEC` is reused from C++ specs and defaults to `0` if unset.

## Control Flow
The GCC driver consults this table when classifying input files. For Objective-C++ source/header inputs, the spec string decides whether to run preprocessing only (`-E`, `-M`, `-MM`), emit intermediate `.mii` output when saving temps or using non-integrated CPP, or invoke `cc1objplus` followed by the assembler stage. Preprocessed `.mii` inputs bypass CPP and go directly to `cc1objplus -fpreprocessed`.

## Dependencies
- Consumed by GCC driver code (`gcc.cc`) rather than by the front end directly.
- Kept intentionally in sync with the C++ spec in `cp/lang-specs.h`.
- Relies on driver spec variables such as `%(cpp_options)`, `%(cc1_options)`, and `%(invoke_as)`.

## Integration Points
- Bridges file extensions to the ObjC++ front end executable `cc1objplus`.
- Aligns Objective-C++ preprocessing behavior with C++ infrastructure while inserting ObjC++-specific executable names.
- Supports precompiled headers through `--output-pch`.

## Risks
- The file is a data table encoded as spec strings, so mistakes are easy to introduce and hard to validate by inspection.
- The comment explicitly says it must stay in sync with the g++ spec; drift can cause mode-specific driver bugs.
- Deprecated alias support must remain compatible without masking the preferred form.

## Test/Build Signals
- Build signal is whether GCC driver tables compile and accept ObjC++ suffixes.
- Behavioral signals come from driver tests covering `-E`, dependency generation, `save-temps`, precompiled headers, and `.mii` handling.
- Regressions would usually appear as wrong `cc1objplus` command lines rather than front-end semantic failures.
