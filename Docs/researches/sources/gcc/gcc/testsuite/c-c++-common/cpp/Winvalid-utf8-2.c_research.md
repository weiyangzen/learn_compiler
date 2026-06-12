# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/Winvalid-utf8-2.c

## Purpose
This file targets Unicode and source-encoding handling in the preprocessor, covering UTF-8 validity, universal character names, or normalization-sensitive identifiers. Top-of-file commentary says: P2295R6 - Support for UTF-8 as a portable source file encoding This test intentionally contains various byte sequences which are not valid UTF-8 { dg-do preprocess { target { c || c++11 } } } { dg-require-effective-targe The harness directives request do preprocess { target { c || c++11, require-effective-target wchar, options "-finput-charset=UTF-8 -Winvalid-utf8", additional-options "-std=gnu99" { target c, plus 75 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-finput-charset=UTF-8 -Winvalid-utf8", "-std=gnu99", <wchar.h>, "invalid UTF-8 character '<80>, "invalid UTF-8 character '<bf>, plus 29 more.

## Control Flow
The test first brings in <wchar.h>, which may seed macros, warnings, or nested fixtures before the main assertions run. Conditional preprocessing drives the main decision points through expressions such as __cplusplus.

## Dependencies
Direct include dependencies are <wchar.h>. It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as invalid UTF-8 character '<80>', invalid UTF-8 character '<bf>', invalid UTF-8 character '<c0>', invalid UTF-8 character '<c1>', plus 14 more are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess { target { c || c++11, require-effective-target wchar, options "-finput-charset=UTF-8 -Winvalid-utf8", additional-options "-std=gnu99" { target c, warning "invalid UTF-8 character '<80>'", warning "invalid UTF-8 character '<bf>'", plus 73 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include invalid UTF-8 character '<80>', invalid UTF-8 character '<bf>', invalid UTF-8 character '<c0>', invalid UTF-8 character '<c1>', invalid UTF-8 character '<f5>', plus 13 more.
