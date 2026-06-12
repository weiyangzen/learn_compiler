# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-16.c

## Purpose
This LP64 s390 test covers `hard-dfp` overrides from the opposite baseline of `-mno-hard-dfp`. It validates that function attributes and pragmas can enable DFP support for selected functions, restore the disabled default, and apply rightmost-wins semantics when both `hard-dfp` and `no-hard-dfp` appear in the same override list.

## Important APIs/Data Structures
- `__attribute__ ((target ("no-hard-dfp")))` and `__attribute__ ((target ("hard-dfp")))`.
- `#pragma GCC target ("no-hard-dfp")`, `#pragma GCC target ("hard-dfp")`, and `#pragma GCC reset_options`.
- DejaGnu `scan-assembler` assertions on `hd0` and `hd1`.
- Option-state is observed through function-local assembly metadata.

## Control Flow
The source starts with a baseline function expected to show `hd0`. Attribute cases then enable `hd1`, keep `hd0`, and exercise both repeated-order forms to verify precedence. The pragma section mirrors that structure and uses explicit resets so later functions return to the original disabled baseline. Mixed pragma/attribute cases at the end ensure the compiler resolves layered overrides consistently.

## Dependencies
- GCC s390 LP64 backend support for the `hard-dfp` option family.
- DejaGnu and `target_attribute` effective-target support.
- Saved temporary assembly/debug output.
- Backend support for rendering `hd` markers in assembly summaries.

## Integration Points
- Companion to `tattr-m64-15.c`, together covering both default polarities for the same option.
- Exercises frontend-to-backend propagation of function-specific target flags.
- Serves as a regression guard for the same annotation and merge infrastructure used by other s390 target-attribute tests.

## Risks
- The test proves option propagation, not execution semantics of decimal floating-point operations.
- It is sensitive to formatting or naming changes in backend markers.
- The file is highly repetitive, making maintenance drift a realistic risk.
- Since it is assemble-only, it does not cover link-time or runtime interactions.

## Test/Build Signals
- Gate: LP64 only.
- Baseline flags include `-mno-hard-dfp`.
- Passing output contains `hd0` by default and `hd1` where local enablement is requested.
- Failures show up as incorrect `hd` markers or failure to restore baseline after `reset_options`.
