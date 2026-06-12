# Research: sources/gcc/contrib/regenerate-sarif-spec-index.py

## Purpose
Regenerates GCC's SARIF section-to-anchor lookup table from a downloaded SARIF 2.1.0 HTML specification file whose anchors are not human-friendly.

## Important APIs/Data Structures
The script builds a dictionary `d` mapping section numbers like `3.14.2` to HTML anchor fragments extracted from table-of-contents paragraphs. It writes those mappings into `../gcc/sarif-spec-urls.def` alongside a `sarif_spec_base_url` constant and a `sarif_spec_anchor_arr[]` initializer.

## Control Flow
It opens the local HTML snapshot using `windows-1252`, scans each line with regexes for TOC entries, extracts the numbered section label and anchor, then emits a small generated C definition file containing the base URL and all collected mappings.

## Dependencies
Uses only Python stdlib (`re` and an unused `pprint` import). It depends on the local file `sarif-v2.1.0-errata01-os-complete.html` being present beside the script.

## Integration Points
This is a source-generation helper for GCC's SARIF diagnostics support. The output file under `gcc/` is intended to be checked in or rebuilt when the spec snapshot changes.

## Risks
The parser relies on the exact HTML structure and CSS classes of the OASIS spec TOC, so any upstream reformatting breaks extraction. Dictionary iteration preserves insertion order in modern Python, but ordering still depends on scan order rather than explicit sorting.

## Test/Build Signals
There is no dedicated test harness here. The generated `.def` file and any downstream SARIF hyperlink behavior are the effective validation signals.
