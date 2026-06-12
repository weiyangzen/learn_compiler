# Research: sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-library-error-stderr.txt

## Purpose
- The fixture begins with `CMake Error \(install-absolute-destination\) at TARGETS-AbsoluteDest-library-error\.cmake:[0-9]+ \(install\):`, which signals the expected observable output for the paired RunCMake case.
- It encodes a fatal diagnostic pattern and therefore acts as a regex-style oracle for parser or validation failures.
- Regex escapes in the payload indicate the harness compares this file against normalized command output rather than literal byte-for-byte text.
- As a `-stderr.txt` artifact, it constrains diagnostics and protects the exact failure mode under regression.

## Important APIs/Data Structures
- The data structure is plain text interpreted as an expected-output oracle by the `RunCMake` harness; escaped regex fragments are part of that contract.
- Notable variables or symbolic tokens present in the file: `TARGETS`, `INSTALL`, `DESTINATION`.

## Control Flow
- There is no executable control flow in the file itself; control flow comes from the harness comparing this fixture against actual process output.
- The file still participates in the scenario timeline as a terminal assertion point that decides whether the preceding script behavior matched expectations.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/install` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error-result.txt`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error-stderr.txt`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error.cmake`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-error-result.txt`.
- It depends on a matching scenario script and harness invocation that produces comparable output in the expected stream or status slot.

## Integration Points
- The main integration point is the `RunCMake/install` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with the harness as an oracle file: matching output here is how the suite decides the paired scenario is stable.

## Risks
- These fixtures are brittle against intentional diagnostic wording changes, path normalization tweaks, or host-specific formatting differences.
- Install tests can fail for reasons unrelated to the local script, such as generator-specific install script generation, filesystem permissions, or platform RPATH behavior.

## Test/Build Signals
- This artifact contributes to `RunCMake/install` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- The build/test signal is fixture comparison: success means the harness observed output compatible with this file after normalizing paths and regex escapes.
