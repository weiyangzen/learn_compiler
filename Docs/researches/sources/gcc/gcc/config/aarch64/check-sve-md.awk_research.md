# Research: sources/gcc/gcc/config/aarch64/check-sve-md.awk

## Purpose
Verifies that the contents section of `aarch64-sve.md` is synchronized with the actual section headings in the machine description file.

## Important APIs/Data Structures
Uses AWK associative arrays `seen` and `order`, counters `seen1`, `seen2`, and `errors`, and pattern matches on comment headings beginning with `;; == ` or `;; ---- `.

## Control Flow
`BEGIN` initializes counters. Each matching heading either records the first occurrence into `order` or checks the second occurrence against the stored sequence, emitting an error on duplicates or mismatches. `END` reports a missing trailing heading if the contents section is incomplete.

## Dependencies
Depends on AWK and on a specific comment-format convention in `aarch64-sve.md`: one copy for the contents list and one copy for the real body headings.

## Integration Points
This script is a build/maintenance guard for the AArch64 machine description. It likely runs in generator or validation steps that keep SVE documentation-like indices aligned with the actual `.md` organization.

## Risks
The checker is format-sensitive: any harmless-looking comment-style change can break it. It also assumes exactly two ordered copies of every heading, so alternative layouts are treated as errors.

## Test/Build Signals
The signal is binary: zero exit means the contents section matches, nonzero exit means drift. Error messages are specific enough to diagnose "missing from contents", "mismatched contents", and "only in contents" cases.
