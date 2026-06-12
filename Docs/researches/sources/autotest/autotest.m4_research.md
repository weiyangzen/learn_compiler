# Research: sources/autotest/autotest.m4

## Purpose
This file is the top-level aggregator for Autotest M4 support. Rather than defining testing macros itself, it assembles the Autotest macro set by including the general and specific Autotest macro libraries.

## Important APIs/data structures
- `m4_include([autotest/general.m4])`
- `m4_include([autotest/specific.m4])`

There are no public `AC_DEFUN` definitions in this file; its “API” is the inclusion boundary it establishes.

## Control flow
During M4 processing, the file is read and immediately expands two include directives. That causes the Autotest general-purpose macros and more specialized test-suite helpers to become available to the current macro-processing context. There is no configure-time shell logic and no deferred behavior within this file itself.

## Dependencies
- Directly depends on `autotest/general.m4` and `autotest/specific.m4`.
- Depends on GNU M4 include semantics and the surrounding Autoconf/Autotest loader that chooses to read this file.

## Integration points
- Serves as the entry point by which a consumer can load the Autotest macro collection in one step.
- Acts as a boundary between the caller and the deeper Autotest implementation files, keeping the top-level include list explicit.

## Risks
- Because it is purely an include shim, missing or relocated included files would break all Autotest macro availability immediately.
- The file itself offers no versioning or validation; any incompatibility is inherited from the included modules.

## Test/build signals
- There are no direct runtime probes or shell outputs.
- Correct behavior is inferred when downstream Autotest macros are recognized after this file is included.
