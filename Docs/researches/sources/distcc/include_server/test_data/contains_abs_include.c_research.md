# Research: sources/distcc/include_server/test_data/contains_abs_include.c

## Purpose
Provides a single absolute-path include to test how the include server handles or rejects non-relative, non-search-path includes.

## Important APIs/Data Structures
The only operative construct is `#include "/love/of/my/life"`.

## Control Flow
Preprocessing immediately attempts to include an absolute filesystem path.

## Dependencies
There is no in-repo dependency target; the point is the path shape itself.

## Integration Points
This fixture is useful for validating policy decisions around absolute includes, sandboxing, and cache keying.

## Risks
Absolute includes can bypass normal include-directory logic and can make analyses host-dependent if the implementation does not normalize or ban them.

## Test/Build Signals
The file is expected to trigger an exceptional or explicitly handled path rather than compile meaningfully in a normal test environment.
