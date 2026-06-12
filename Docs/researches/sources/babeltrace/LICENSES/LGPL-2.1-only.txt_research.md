# Research: sources/babeltrace/LICENSES/LGPL-2.1-only.txt

## Purpose
Stores the GNU LGPL version 2.1 text for library-oriented material licensed as `LGPL-2.1-only`.

## Important APIs/data structures
The document distinguishes works based on the library from works that use the library, and covers copying, modification, relinking, source availability, warranty, and optional GPL conversion terms.

## Control flow
SPDX tags identify LGPL-2.1-only files. Distribution packaging includes the terms so downstream library users understand linking and modification obligations.

## Dependencies
Depends on correct file-level licensing and top-level distribution packaging.

## Integration points
Relevant to shared library distribution, downstream packaging, compliance manifests, and legal review for libbabeltrace-related artifacts.

## Risks
The `only` qualifier prevents automatic use under later LGPL versions. Static linking or library modification can trigger additional compliance requirements.

## Test/build signals
No direct build signal. License scanners and package review are the meaningful checks.
