# Research: sources/babeltrace/LICENSES/FSFULLR.txt

## Purpose
Stores the FSF unlimited-copying license text with retention requirement for files using the `FSFULLR` SPDX identifier.

## Important APIs/data structures
The key term is unlimited permission to copy and distribute, with or without modification, as long as the notice is preserved.

## Control flow
Files declare FSFULLR through SPDX metadata. The license file is shipped in the source distribution for scanner and reviewer resolution.

## Dependencies
Depends on correct SPDX tagging and `Makefile.am` distribution coverage.

## Integration points
Commonly relevant to generated-build support files or imported FSF-origin text.

## Risks
The notice-preservation requirement can be missed because the license is very short. Incorrect license substitution can confuse downstream audits.

## Test/build signals
No executable signal. Packaging and license scanning provide validation.
