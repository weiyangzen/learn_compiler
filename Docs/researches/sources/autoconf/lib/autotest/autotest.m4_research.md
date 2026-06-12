# Research: sources/autoconf/lib/autotest/autotest.m4

## Purpose
This file is the thin entry point for Autotest’s M4 macro set. Rather than defining test-suite macros itself, it assembles the Autotest layer by including the general and specific macro libraries that do the real work.

## Important APIs/data structures
- `m4_include([autotest/general.m4])` loads the base Autotest macro definitions.
- `m4_include([autotest/specific.m4])` loads more specialized Autotest support.
- The file’s effective data structure is therefore the ordered include list that defines the Autotest public surface.

## Control flow
There is no configure-time shell logic here. During M4 expansion, the file includes `autotest/general.m4` first and `autotest/specific.m4` second. That ordering matters because later definitions may build on or refine earlier ones.

Operationally, this file serves as a composition root: consumers include `autotest.m4`, and M4 recursively pulls in the two component files, after which all exported Autotest macros become available to the caller.

## Dependencies
- Directly depends on `sources/autoconf/lib/autotest/general.m4` and `sources/autoconf/lib/autotest/specific.m4`.
- Depends on standard M4 include processing and on those included files being locatable relative to the macro search path.

## Integration points
- Provides a single include target for code that wants the full Autotest macro suite.
- Establishes the load order between Autotest’s general and specific layers.

## Risks
- The file is small but load-order sensitive; swapping or omitting includes can break macro availability or override relationships.
- Any relocation of the included files or change to the M4 include path will surface here first as an include failure.

## Test/build signals
- Positive signal is successful expansion of downstream Autotest macros after including this file.
- Failure signals are missing-include or undefined-macro errors originating from `autotest/general.m4` or `autotest/specific.m4` not being loaded as expected.
