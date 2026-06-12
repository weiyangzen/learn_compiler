# Research: sources/babeltrace/LICENSES/GPL-2.0-only.txt

## Purpose
Provides the GNU GPL version 2 text for files explicitly licensed as `GPL-2.0-only`.

## Important APIs/data structures
The document defines copy, distribution, modification, source-code, warranty, and termination obligations for GPLv2-only material.

## Control flow
Source files use SPDX metadata to select GPL-2.0-only. Packaging includes the license text so recipients can satisfy the obligation to receive the GPL terms.

## Dependencies
Depends on SPDX tags, source distribution completeness, and package metadata.

## Integration points
Integrates with license scanners, downstream packaging review, and any build artifacts derived from GPLv2-only source.

## Risks
The `only` variant does not permit automatic upgrade to later GPL versions. Mixing it with incompatible licenses can constrain redistribution.

## Test/build signals
No compile signal. Compliance scans and source package checks are the relevant validation points.
