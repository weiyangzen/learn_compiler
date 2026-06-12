# Research: sources/babeltrace/LICENSES/FSFAP.txt

## Purpose
Provides the FSF All Permissive License text for small support files that carry the `FSFAP` SPDX identifier.

## Important APIs/data structures
The document is a short permissive license granting copying and distribution with or without modification, provided copyright and license notices are preserved.

## Control flow
SPDX-labeled files point to this license text. Release packaging includes it for recipients and automated license review.

## Dependencies
Depends on source annotations and inclusion in the top-level distribution list.

## Integration points
Typically integrates with build support snippets, macro fragments, or small helper files where FSFAP is common.

## Risks
Its brevity makes exact text preservation important. Misidentifying FSFAP material as MIT or GPL can distort compliance output.

## Test/build signals
No build behavior. License scanner recognition and distribution completeness are the test signals.
