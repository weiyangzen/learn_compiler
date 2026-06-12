# Research: sources/babeltrace/LICENSES/GPL-2.0-or-later.txt

## Purpose
Provides GPL version 2 license text for files licensed as `GPL-2.0-or-later`.

## Important APIs/data structures
The text contains GPLv2 terms, while the SPDX identifier communicates permission to use GPLv2 or later GPL versions.

## Control flow
Files declare the license with SPDX. Distributions include this text, and downstream consumers decide whether to operate under GPLv2 or a later compatible GPL version.

## Dependencies
Depends on correct SPDX identifiers and inclusion in the release archive.

## Integration points
Used by license scanners, downstream packaging, and compliance documentation for GPL-family files.

## Risks
Confusing `or-later` with `only` changes compatibility analysis. Omission from release packages can break recipient notice expectations.

## Test/build signals
No runtime behavior. License audit and distribution validation are the signals.
