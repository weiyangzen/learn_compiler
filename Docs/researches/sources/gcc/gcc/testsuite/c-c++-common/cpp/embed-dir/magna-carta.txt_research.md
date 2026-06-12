# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-dir/magna-carta.txt

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior.

## Important APIs/Data Structures
The important test surface is the raw preprocessing syntax itself rather than reusable functions or data structures.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
