# Research: sources/babeltrace/LICENSES/PSF-2.0.txt

## Purpose
Stores the Python Software Foundation License 2.0 text for Python-origin material or bundled Python-related components.

## Important APIs/data structures
The document includes Python license history plus PSF terms for reproduction, derivative works, distribution, attribution preservation, warranty disclaimer, and liability limits.

## Control flow
Files or vendored material identify PSF-2.0 through SPDX or package metadata. The license text is included with source distributions to satisfy notice and review requirements.

## Dependencies
Depends on correct Python-related license annotations and `Makefile.am` packaging inclusion.

## Integration points
Supports Python tooling, vendored Python material, license scanners, downstream package review, and SBOM generation.

## Risks
Python license history can be nuanced; scanners should resolve the intended PSF-2.0 identifier rather than infer from arbitrary Python references. Omission weakens compliance evidence for Python-origin code.

## Test/build signals
No build execution. License scanning and distribution completeness are the validation signals.
