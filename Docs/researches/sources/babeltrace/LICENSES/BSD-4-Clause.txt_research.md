# Research: sources/babeltrace/LICENSES/BSD-4-Clause.txt

## Purpose
Provides canonical BSD 4-Clause license text for components carrying the `BSD-4-Clause` SPDX identifier.

## Important APIs/data structures
The significant structures are the four redistribution conditions, including advertising acknowledgment and endorsement restrictions, plus the warranty disclaimer.

## Control flow
SPDX-labeled files point to this license text. Release packaging distributes it with the source so downstream users can satisfy notice and advertising-clause obligations.

## Dependencies
Depends on correct SPDX use and on `Makefile.am` including the file in `EXTRA_DIST`.

## Integration points
Feeds license scanners, package compliance manifests, and release archives. It is especially relevant for legacy imported code with an advertising clause.

## Risks
BSD-4-Clause has stricter attribution obligations than BSD-2-Clause. Misclassifying it as a simpler BSD license could create downstream compliance failures.

## Test/build signals
No build execution. License audit tooling and distribution completeness checks are the relevant signals.
