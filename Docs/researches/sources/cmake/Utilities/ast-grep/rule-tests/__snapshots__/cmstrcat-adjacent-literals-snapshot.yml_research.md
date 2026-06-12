# Research: sources/cmake/Utilities/ast-grep/rule-tests/__snapshots__/cmstrcat-adjacent-literals-snapshot.yml

## Purpose
This snapshot file captures the expected ast-grep findings and autofix outputs for rule `cmstrcat-adjacent-literals`. It complements the hand-authored rule-test YAML by pinning the exact rewritten text and highlighted source spans for invalid examples.

## Important APIs/Data Structures
- `id=cmstrcat-adjacent-literals` ties the snapshot set to its rule/test pair.
- `snapshots:` maps each invalid fixture snippet to recorded expectations for 34 case(s).
- `fixed:` records the post-autofix output when the rule supplies one, and `labels:` records primary/secondary span annotations with byte offsets into the fixture string.

## Control Flow
- The snapshot is not executable logic by itself; the test harness compares current rule output against these stored expectations.
- If the rule still matches but produces different fixes or label ranges, the snapshot test fails and forces maintainers to inspect whether the change is intentional.

## Dependencies
- It depends on the paired rule-test YAML providing the same invalid inputs and on the rule definition remaining keyed by the same `id`.
- Its label offsets also depend on ast-grep’s parser and match-highlighting behavior staying stable.

## Integration Points
- This file is a golden-output artifact for the repository’s ast-grep rule regression suite.

## Risks
- Snapshots can become mechanically stale: they may fail after benign parser or formatting changes even when the rule’s semantic intent is still correct.
- Conversely, blindly updating snapshots can mask an unintended matcher or autofix regression.

## Test/Build Signals
- Exact snapshot matches are the signal that autofix text and labeled match spans have remained stable.
- Any snapshot diff deserves review because it usually indicates a real behavior change, not just a binary pass/fail toggle.
