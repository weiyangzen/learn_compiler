# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-11.c

## Purpose
This test covers LP64 `warn-framesize` overrides starting from a baseline of `-mwarn-framesize=0`. It confirms that per-function target attributes and pragmas can enable `warn-framesize=512`, restore `0`, and obey last-option-wins ordering for repeated `warn-framesize` values.

## Important APIs/Data Structures
- `__attribute__ ((target ("warn-framesize=512")))` and `__attribute__ ((target ("warn-framesize=0")))`.
- `#pragma GCC target ("warn-framesize=...")` with `#pragma GCC reset_options`.
- DejaGnu `scan-assembler` markers `wf512` and `wf0`.
- No runtime data structures; the file is purely a compile-time option matrix.

## Control Flow
The source first checks the translation-unit default with `fn_default_start`, expecting `wf0`. It then runs attribute-based cases that set `wf512`, revert to `wf0`, and repeat the same option twice in opposing orders to verify precedence. The pragma half of the file mirrors those scenarios and uses `reset_options` to ensure later declarations inherit the original command-line baseline. Mixed pragma-plus-attribute declarations later in the source further test cross-mechanism precedence.

## Dependencies
- GCC s390 LP64 backend support for `warn-framesize`.
- DejaGnu harness with `target_attribute`.
- Saved assembly annotations containing `wf` summaries.
- Stable mapping from option values to marker strings.

## Integration Points
- Sits in the option-sweep tests for s390 target attributes, focusing on a numeric warning threshold rather than code-generation flags.
- Validates the same target-option merge path used by both `target` attributes and `#pragma GCC target`.
- Its baseline and override pattern matches neighboring files, making it easy to compare across option families.

## Risks
- The test verifies metadata emission, not whether actual frame-size diagnostics fire at the requested thresholds.
- It is brittle against annotation spelling changes.
- Maintaining two mirrored halves plus mixed cases increases repetition-related maintenance risk.
- Empty functions mean stack usage is never large enough to exercise the warning mechanism itself.

## Test/Build Signals
- Build gate: LP64.
- Baseline flags include `-mwarn-framesize=0`.
- Success is indicated by `wf0` on default/reset functions and `wf512` on explicitly overridden ones.
- Wrong `wf` markers indicate problems with scope restoration or duplicate-option precedence.
