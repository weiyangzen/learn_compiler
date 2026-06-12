# Research: sources/gcc/gcc/testsuite/ada/acats-4/run_all.sh

## Purpose
This script drives ACATS-4 execution with GNAT, handling support generation, helper C compilation, per-test builds, test execution, and summary reporting for the Ada 2012 generation of the suite.

## Important APIs/data structures
- It reuses the same shell helper functions and counters as ACATS-3.
- `EXTERNAL_OBJECTS` mappings now include `cxb30180.o` and `cxb30240.o` in addition to earlier helper objects.
- The per-test Ada language mode defaults to `-gnat2012`, distinguishing this runner from ACATS-3's `-gnat2005` and ACATS-2's `-gnat95`.

## Control flow
The control flow matches ACATS-3 closely: log configuration, optionally set up shared parallel support, generate target-dependent support files, compile helper C sources, then iterate through chapters and test stems. For each test it decides extra flags, discovers the main file, selects external helper objects by stem, builds with GNAT, runs through DejaGnu, parses ACATS success markers, and updates final pass/failure/unsupported counts.

## Dependencies
The script depends on the GCC object-tree GNAT toolchain, DejaGnu `EXPECT`, shell utilities, and the ACATS-4 support/test directories. It expects the helper C files in `tests/cd` and `tests/cxb` to be available for support compilation.

## Integration points
This runner is the central integration layer for the listed ACATS-4 files. It binds test stems to companion C objects, including the new Ada-callback case `cxb3018` and the variant-formatting case `cxb3024`, and executes the resulting mixed-language binaries.

## Risks
The generation-sensitive Ada mode is the main semantic risk: using the wrong runner changes accepted language features and can invalidate conclusions from otherwise identical helper C code. Filename-driven test discovery and object selection remain brittle maintenance points.

## Test/build signals
`acats.sum` and `acats.log` are the primary artifacts. The runner prints explicit failures for support generation or C compilation and reports final expected-pass and unexpected-failure counts after execution.
