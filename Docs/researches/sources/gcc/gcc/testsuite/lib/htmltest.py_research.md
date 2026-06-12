# Research: sources/gcc/gcc/testsuite/lib/htmltest.py

## Purpose
Provides small assertion helpers for GCC tests that validate HTML diagnostic output. The module centralizes namespace-aware XML parsing and common structural checks so individual pytest files can focus on expected diagnostics instead of raw tree walking.

## Important APIs/Data Structures
`html_tree_from_env()` reads `HTML_PATH`, appends `.html`, and returns an `xml.etree.ElementTree` parse tree. `XHTML`, `SVG`, and `ns` define namespace bindings used by all XPath queries. `make_tag`, `assert_tag`, and `assert_class` are low-level helpers. `assert_quoted_line`, `assert_annotation_line`, `assert_frame`, and `assert_event_range_with_margin` check specific HTML fragments. `get_diag_by_index`, `get_message_within_diag`, and `get_locus_within_diag` expose reusable lookup points.

## Control Flow
Tests first call `html_tree_from_env()`, then locate a diagnostic block by numeric id, then assert nested table/div/span structure. The file is assertion-driven: failures abort immediately and act as the test oracle.

## Dependencies
Uses `os` for environment lookup and `xml.etree.ElementTree` for parsing and traversal.

## Integration Points
Designed for GCC testsuite Python checks that receive generated HTML paths via environment variables. The helper assumes GCC’s HTML emitter uses classes such as `gcc-diagnostic-list`, `gcc-message`, and `locus`.

## Risks
Assertions are tightly coupled to exact XHTML tag names, class names, and table layout, so any renderer refactor can break tests even if user-visible output is still acceptable. `assert_event_range_with_margin` is intentionally incomplete, which limits coverage for richer path/event rendering.

## Test/Build Signals
This file is itself test infrastructure. Success means downstream pytest cases can parse generated `.html` output; failures usually indicate changed diagnostic HTML markup or missing `HTML_PATH`.
