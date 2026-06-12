# Research: sources/automake/PLANS/texi/warnings-for-automake-ng-compatibility.txt

## Purpose
This note describes warning-only discouragement for certain Texinfo filename conventions to ease compatibility with Automake-NG ideas without forcing removals in mainline Automake.

## Important APIs/data structures
- The subject is Texinfo input suffix handling for `.txi`, `.texinfo`, and suffix-less generated Info files.
- The document distinguishes shipped warning behavior from intentionally absent future removals.

## Control flow
The note states that Automake 1.13.2 began discouraging less-tested Texinfo setups through warnings, motivated partly by Automake-NG compatibility and partly by a desire to steer users away from rare configurations. It then explicitly rejects a later hard-removal path as needless incompatibility for mainline Automake.

## Dependencies
- Depends on Automake's Texinfo warning machinery and file naming rules.
- Influenced by Automake-NG experiments, but not by a shared implementation requirement.

## Integration points
This rationale feeds into warning categories and documentation-generation diagnostics rather than parser or build-graph mechanics. It helps maintainers justify warnings without planning semantic breakage.

## Risks
- Warning on uncommon but valid setups can create noise for projects that intentionally use those naming patterns.
- The split between warning-only mainline behavior and stricter Automake-NG behavior can confuse users comparing projects.

## Test/build signals
- The practical signal is emitted warnings for discouraged suffixes while builds still complete successfully.
- The note also implies a no-regression requirement: those naming forms should remain accepted by mainline Automake.
