# Research: sources/bison/examples/local.mk

## Purpose
This is the top-level examples build coordinator. It combines extraction from the Texinfo manual, distribution policy for generated tutorial sources, common test harness setup, and inclusion of the language-specific example sub-suites.

## Important APIs/Data Structures
Important structures are `dist_noinst_SCRIPTS` for `extexi` and `test`, `TEST_LOG_COMPILER`, warning-flag variables, extraction variables (`doc`, `extexi`, `extract`, `extracted`), the `%D%/extracted.stamp` rule, `dist-hook`/`examples-unline`, `examplesdir`, and the `include` directives for `c`, `c++`, `d`, and `java` subtrees.

## Control Flow
The file first establishes shared test-harness configuration, then defines how examples are extracted from `doc/bison.texi` into buildable sources and how those generated files are cleaned or packed into dist tarballs. Finally it sets up the examples documentation directory and imports each language-specific `local.mk` fragment.

## Dependencies
It depends on the Texinfo manual, `doc/version.texi`, the `extexi` script, Automake distribution hooks, Perl for `examples-unline`, and the included language-specific fragments. Optional `EXTEXIFLAGS = --synclines` is enabled when GCC warnings are in use.

## Integration Points
This file integrates almost every example-related artifact in the repository subset: extracted tutorial sources for `mfcalc`/`rpcalc`, the generic test runner `examples/test`, and the language sub-aggregators. It is the umbrella build-system entry point for the entire examples tree.

## Risks
Extraction and distribution are the main risk areas: if `extracted.stamp` logic breaks, generated tutorial sources drift from the manual; if the dist-hook unline step breaks, release tarballs carry unreadable `#line` noise or stale content. Because many sub-fragments depend on variables defined here, small changes can ripple widely.

## Test/Build Signals
Signals include creation of `%D%/extracted.stamp`, use of `TEST_LOG_COMPILER = $(SHELL) $(top_srcdir)/%D%/test`, and `include` lines for every language family. The dist hook that strips synclines is another explicit build/distribution signal.
