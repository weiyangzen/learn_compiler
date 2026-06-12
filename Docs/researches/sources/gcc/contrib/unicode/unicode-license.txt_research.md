# Research: sources/gcc/contrib/unicode/unicode-license.txt

## Purpose
This file is the local copy of the Unicode data/software license text packaged alongside GCC's vendored Unicode inputs. It documents redistribution terms for Unicode data files and software used by the generators in `contrib/unicode`.

## Important APIs/data structures
There is no executable API. The meaningful structure is legal: scope definitions for "Unicode Data Files" and "Software", an acceptance notice, a copyright-and-permission grant, and warranty/liability disclaimers.

## Control flow
There is no control flow. Repository tooling treats it as static reference material rather than input to code generation.

## Dependencies
The file depends on Unicode's licensing regime, and several neighboring data files rely on it for local provenance. Within the repository, `update-copyright.py` explicitly excludes this file from automated copyright normalization, reflecting that it is third-party text with its own rules.

## Integration points
Its main integration point is compliance rather than runtime behavior: scripts like `gen_libstdcxx_unicode_data.py` and the vendored Unicode text files are distributed under terms that point back to this license copy. Contributors updating Unicode inputs should keep this file aligned with the imported dataset's legal requirements.

## Risks
Because it is a static copy, it can drift from current Unicode terms if data files are refreshed but the license text is not reviewed. The file begins with a UTF-8 BOM, which is harmless for text display but worth noting if a tool expects pure ASCII or exact byte-for-byte comparisons.

## Test/build signals
There are no build signals in the usual sense. The main maintenance signal is process-oriented: any Unicode data refresh should include a license review, and the fact that `update-copyright.py` skips this file is evidence that the repository already treats it as externally maintained material.
