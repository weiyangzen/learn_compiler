# Research: sources/coccinelle/scripts/cpptests.sh

## Purpose
- This file is a batch runner and reporter for C++ semantic patch tests.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Named entry points include `cat_tags_file, read_tags_file, populate_ref_to_test_array, check_tags_sanity, print_results`.
- External tool surface includes `spatch, make, grep, sed, txt2html, wc, cmp, rm, head, cat`.

## Control Flow
- Execution is organized around helper routines such as `cat_tags_file, read_tags_file, populate_ref_to_test_array, check_tags_sanity, print_results` plus a top-level argument/environment setup block.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.
- Option parsing gates behavior into multiple modes rather than one fixed action.

## Dependencies
- Hard dependencies visible in the body include `spatch, make, grep, sed, txt2html, wc, cmp, rm, head, cat`.
- Embedded file/path references include `access_specifiers_0.cocci, access_specifiers_1.cocci, access_specifiers_1_class.cocci, access_specifiers_2.cocci, access_specifiers_3.cocci, access_specifiers_4.cocci, addremvec_failure.cocci, aggregate_initialization_failure.cocci, attributeu.cocci, auto_failure.cocci, autoloop_failure.cocci, bool1.cocci`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- Ties the C++ test corpus to `spatch`, parse-only checks, expected `.cmp` comparisons, and optional HTML/reference output.
- Associative arrays for failures, broken tests, and cppreference tags make it a reporting layer on top of the lower-level engine and fixture files.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `cpptests.sh` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `spatch, make, grep, sed, txt2html, wc, cmp, rm, head, cat`.
- Contains 5 named helper routine(s), indicating a nontrivial control surface.
