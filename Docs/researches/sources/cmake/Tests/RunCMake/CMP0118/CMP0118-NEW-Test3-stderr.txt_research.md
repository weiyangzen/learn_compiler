# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-NEW-Test3-stderr.txt

## Purpose
This fixture records the expected stderr pattern for the paired test case, allowing the RunCMake harness to prove diagnostics and policy warnings are stable.

## Important APIs/Data Structures
Important patterns: `^Generated_with_full_path1\.txt: # 1a # GENERATED = `1`` `Generated_with_full_path1\.txt: # 1b # GENERATED = `1`` `Generated_with_full_path1\.txt: # 2a # GENERATED = `1``

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module.

## Integration Points
Its closest sibling integration points are `CMP0118-NEW-Test3-result.txt`, `CMP0118-NEW-Test3.cmake`, `CMP0118-NEW-Test3b-result.txt`, `CMP0118-NEW-Test3b-stderr.txt`, `CMP0118-NEW-Test3b.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stderr` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
