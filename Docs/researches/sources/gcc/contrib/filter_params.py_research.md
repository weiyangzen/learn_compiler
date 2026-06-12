# Research: sources/gcc/contrib/filter_params.py

## Purpose
`filter_params.py` rewrites GCC source text into a Doxygen-friendlier form by stripping or normalizing GCC-specific macros and converting comment blocks to `@verbatim` form. It can act as a file filter or, when run without filenames, execute its own unit tests.

## Important APIs/Data Structures
The main API is `filter_src(text)`, which applies a sequence of regular-expression transforms to a whole source file. It removes `GTY((...))`, `ATTRIBUTE_UNUSED`, and `PARAMS((...))`, rewrites `ENUM_BITFIELD(...)`, and converts left-column C comments into `/** @verbatim ... @endverbatim */`. `FilteringTests` provides a fairly extensive in-file `unittest` suite covering each transform.

## Control Flow
If filenames are provided, `act_on_files()` reads each file and prints the transformed result. Otherwise `unittest.main()` runs the embedded test suite. Within `filter_src()`, transforms are applied in a fixed order: comment conversion, GTY removal, `ATTRIBUTE_UNUSED` stripping, `PARAMS` normalization, and `ENUM_BITFIELD` replacement.

## Dependencies
It uses Python standard-library modules `re`, `sys`, and `unittest`. The sibling shell wrapper `filter_gcc_for_doxygen` is an external caller.

## Integration Points
This module is the substantive engine behind GCC's Doxygen filtering setup. Because it is both library-like and self-testing, other scripts could also import `filter_src()` directly if needed.

## Risks
Regex-only source rewriting is approximate: comment conversion rewrites every `*/`, GTY removal assumes balanced simple `((...))` patterns, and left-column comment heuristics may over-transform intentional formatting. The module is tailored to GCC idioms and may behave poorly on unrelated C/C++ codebases.

## Test/Build Signals
This file has the strongest built-in test signal in the subset: running it without arguments executes unit tests for each documented transform. Successful tests confirm both the Doxygen wrapper path and the standalone filtering logic.
