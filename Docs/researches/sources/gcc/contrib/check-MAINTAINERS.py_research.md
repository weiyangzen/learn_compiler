# Research: sources/gcc/contrib/check-MAINTAINERS.py

## Purpose
Validates ordering and formatting of selected sections in GCC’s `MAINTAINERS` file. It checks surname-based alphabetical order, spacing rules, column alignment, email formatting, absence of tabs, and presence of expected sections.

## Important APIs/data structures
- Global `exit_code` accumulator.
- `get_surname(name)`: surname extraction with hard-coded special cases and accent stripping through `unidecode`.
- `check_group(name, lines, columns)`: validates one logical section against fixed column boundaries and sorted order.
- `sections`: list of expected section descriptors containing heading text, paragraph offset, and column positions.

## Control flow
The script first validates CLI usage and loads the target file. It rejects tabs globally, then iterates over non-empty paragraph groups using `itertools.groupby`. When it encounters one of the expected section headings, it counts paragraphs until the relevant body block and then sends that block to `check_group`.

`check_group` validates leading/trailing spaces, fixed-column field structure, double-space anomalies inside fields, email delimiters, and alphabetical order by surname. When order is wrong it prints an `ndiff` against the sorted form. Missing sections and formatting violations update specific nonzero exit codes before the script exits.

## Dependencies
- Standard library: `locale`, `sys`, `difflib.ndiff`, `itertools.groupby`.
- Third-party: `unidecode`.
- Locale dependency on `en_US.utf8`.

## Integration points
- Intended as a maintenance lint for the `MAINTAINERS` file rather than the compiler itself.
- Its output is suitable for CI or pre-commit style checks on maintainer-list updates.

## Risks
- Parsing is tightly coupled to the current paragraph structure and column layout of `MAINTAINERS`.
- The locale setting can fail on systems without `en_US.utf8`.
- Special-casing individual names means the script needs manual maintenance as exceptional surnames change.

## Test/build signals
- Exit code `0` means all targeted sections are present, formatted correctly, and ordered correctly.
- Distinct exit codes identify classes of formatting failure, which is useful for automation.
- The printed `ndiff` is the main debugging signal when ordering is wrong.
