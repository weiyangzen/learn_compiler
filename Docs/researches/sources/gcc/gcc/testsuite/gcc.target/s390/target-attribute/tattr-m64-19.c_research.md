# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-19.c

## Purpose
This LP64 s390 assembly test verifies function-specific control of hardware transactional memory (`htm`) support when the command-line baseline enables it with `-mhtm`. The test confirms that attributes and pragmas can disable HTM for selected functions, re-enable it, and consistently apply the last specified value when conflicting entries are repeated.

## Important APIs/Data Structures
- `__attribute__ ((target ("htm")))` and `__attribute__ ((target ("no-htm")))`.
- `#pragma GCC target ("htm")`, `#pragma GCC target ("no-htm")`, and `#pragma GCC reset_options`.
- DejaGnu `scan-assembler` checks for `ht1` and `ht0`.
- Function declarations are the test carriers; there are no runtime structures.

## Control Flow
The baseline function must show `ht1`, matching the translation-unit default. Attribute-based test cases then switch to `ht0`, preserve `ht1`, and provide both `no-htm,htm` and `htm,no-htm` sequences to validate precedence. The pragma section repeats the same structure, with `reset_options` proving that later functions return to the original enabled baseline. Mixed pragma/attribute combinations later in the source extend the same conflict-resolution checks across both override mechanisms.

## Dependencies
- GCC s390 LP64 backend support for the HTM target option.
- DejaGnu testsuite support and `target_attribute` capability detection.
- Saved temporary assembly/debug output containing `ht` markers.
- Stable backend annotation conventions for HTM state.

## Integration Points
- Part of the systematic s390 target-attribute coverage, focusing on a hardware feature toggle rather than a numeric tuning value.
- Exercises shared compiler logic for merging command-line target options with pragma and attribute overrides on a per-function basis.
- The emitted `ht` markers provide regression coverage for backend annotation output alongside semantic option propagation.

## Risks
- The test does not emit transactional instructions, so it cannot prove HTM codegen behavior directly.
- It is vulnerable to false failures if backend marker text changes.
- The repetitive structure can mask maintenance mistakes.
- LP64-only coverage means 31-bit HTM override behavior is not validated here.

## Test/Build Signals
- Build gate: `lp64`.
- Baseline options include `-mhtm`.
- Pass signal: baseline/reset functions show `ht1`, explicitly disabled ones show `ht0`, and repeated directives follow last-wins ordering.
- Failure signal: any incorrect `ht` marker suggests broken scoping, precedence, or per-function option propagation.
