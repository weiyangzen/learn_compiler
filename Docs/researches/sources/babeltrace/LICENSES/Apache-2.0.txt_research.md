# Research: sources/babeltrace/LICENSES/Apache-2.0.txt

## Purpose
Provides the canonical Apache License 2.0 text for SPDX-referenced files in the Babeltrace distribution.

## Important APIs/data structures
This is not executable code. Its operative structures are the license sections covering copyright grant, patent grant, redistribution conditions, contribution handling, trademark limits, warranty disclaimer, and liability limitation.

## Control flow
The compliance path is documentary: source files identify Apache-2.0 with SPDX metadata, distribution packaging includes this file, and downstream redistributors use the text to satisfy license-copy obligations.

## Dependencies
Depends on accurate SPDX identification in source files and on packaging rules that include `LICENSES/Apache-2.0.txt`. It is listed in the top-level `Makefile.am` `EXTRA_DIST`.

## Integration points
Integrates with release tarballs, license scanners, SBOM generation, and downstream legal review. It supports files or imported components that declare `SPDX-License-Identifier: Apache-2.0`.

## Risks
Changing this text would break canonical license expectations. Omitting it from distributions could make SPDX references harder to audit. Apache-2.0 patent terms can matter when combining with other licenses.

## Test/build signals
There is no compile signal. Distribution checks, SPDX scanners, and `make distcheck`-style packaging validation are the relevant signals that this license document remains available.
