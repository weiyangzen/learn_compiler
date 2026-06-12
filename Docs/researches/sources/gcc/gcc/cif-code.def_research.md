# Research: sources/gcc/gcc/cif-code.def

## Purpose
`cif-code.def` is an X-macro definition file for GCC's inlining-result codes. It defines the symbolic reasons why an inline attempt succeeded, failed, or was not considered, along with a finality classification and user-facing diagnostic text.

## Important APIs/Data Structures
- Every entry uses `DEFCIFCODE(code, finality, string)`.
- The first entry, `OK`, is explicitly required to remain first.
- The second field distinguishes result classes such as `CIF_FINAL_NORMAL` and `CIF_FINAL_ERROR`.
- The third field provides localized explanation strings through `N_(...)` or `NULL`.

## Control Flow
There is no runtime control flow here. The file is included multiple times by consumers that redefine `DEFCIFCODE` to generate enums, lookup tables, or diagnostic text mappings.

## Dependencies
It depends on consumers providing the `DEFCIFCODE` macro and, for most messages, the `N_` localization macro. Conceptually it belongs to GCC's callgraph/inliner subsystem even though it contains only data.

## Integration Points
Inlining logic elsewhere records one of these codes on a call edge or decision record, and diagnostic/reporting code later converts the code back into a message. The file is therefore part of the contract between inliner heuristics and any UI or dump layer that explains those decisions.

## Risks
Ordering is semantically significant because `OK` must stay first. Adding, reordering, or changing strings can silently alter enum values or diagnostic stability in consumers. The file also mixes "hard error" and "normal refusal" cases, so a wrong finality tag could change optimization behavior or reporting severity.

## Test/Build Signals
The strongest signals are compile-time breakage in X-macro consumers and behavioral changes in inliner diagnostics or dumps. Because the file is pure declarative data, regressions would usually appear in optimization reports, test-suite expectations, or mismatched enum/table generation rather than in isolated runtime failures.
