# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-17.c

## Purpose
This file validates LP64 s390 handling of `hard-float` versus `soft-float` target overrides when the command-line baseline is `-mhard-float`. It checks that attributes and pragmas can selectively force `soft-float`, preserve `hard-float`, and honor rightmost-wins semantics for repeated floating-point mode directives.

## Important APIs/Data Structures
- `__attribute__ ((target ("hard-float")))` and `__attribute__ ((target ("soft-float")))`.
- `#pragma GCC target ("hard-float")`, `#pragma GCC target ("soft-float")`, and `#pragma GCC reset_options`.
- DejaGnu scans for `hf1` and `hf0`.
- Empty function definitions used to bind option states to function-local assembly output.

## Control Flow
The baseline function records the expected `hf1` state. Attribute-based cases then force `hf0`, keep `hf1`, and provide duplicated option lists in both orders so the final token determines the expected result. The pragma section repeats the same scenarios and resets to the translation-unit defaults after each scoped override. Mixed pragma/attribute combinations later in the file confirm consistent precedence when both mechanisms are layered.

## Dependencies
- GCC s390 LP64 backend with hard/soft floating-point mode support.
- DejaGnu infrastructure and `target_attribute` gating.
- Assembly/debug output preserving the `hf` markers.
- Stable encoding of floating-point mode summaries in backend output.

## Integration Points
- One member of the s390 target-option sweep, specifically around floating-point ABI/codegen mode selection.
- Exercises the same function-specific target-option merge path shared across attributes, pragmas, and command-line defaults.
- Supports regression detection for backend per-function option summaries.

## Risks
- The test does not use floating-point operations, so it cannot prove ABI or instruction-selection differences.
- Output-marker refactors can break the test without semantic regressions.
- The repetitive matrix is easy to damage with copy-paste edits.
- Assemble-only mode omits runtime compatibility coverage.

## Test/Build Signals
- Build gate: LP64.
- Baseline flags include `-mhard-float`.
- Pass condition: `hf1` on baseline/reset functions and `hf0` on functions explicitly switched to `soft-float`.
- Incorrect `hf` markers indicate broken precedence, scoping, or per-function option application.
