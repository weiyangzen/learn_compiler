# Research: sources/babeltrace/LICENSES/BSL-1.0.txt

## Purpose
Stores the Boost Software License 1.0 text for files or dependencies that use the `BSL-1.0` SPDX identifier.

## Important APIs/data structures
This legal document grants broad use, reproduction, distribution, execution, transmission, and derivative-work permissions, while requiring preservation of notices except in some object-code-only outputs.

## Control flow
SPDX tags in source identify BSL-1.0 material. The file is shipped in distributions so recipients can review and preserve the license text as required.

## Dependencies
Depends on source annotations and top-level packaging inclusion.

## Integration points
Integrates with release tarballs, license scanning, third-party dependency tracking, and downstream distribution metadata.

## Risks
The license is permissive, but notice preservation still matters. Incorrect omission from packaged source can make compliance review incomplete.

## Test/build signals
There is no runtime signal. Packaging checks and license scans validate that BSL-1.0 references resolve to this included text.
