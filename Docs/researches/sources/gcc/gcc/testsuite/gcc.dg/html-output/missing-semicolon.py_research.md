# Research: sources/gcc/gcc/testsuite/gcc.dg/html-output/missing-semicolon.py

## Purpose
Pytest-side validator for GCC HTML diagnostics, checking the structured XHTML emitted for a known failing input fixture.

## Important APIs/Data Structures
- Key entry points/functions: `html_tree`, `test_basics`.

## Control Flow
The module obtains an HTML tree fixture and then uses `test_basics` to walk the emitted XHTML structure node by node. Assertions on the title, diagnostic blocks, quoted spans, logical/physical location fields, and suggested-fix patch make the flow fail immediately on any markup regression.

## Dependencies
- Python imports: `htmltest`, `pytest`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-error "expected ';' before '.' token" `.
- Integration point is the HTML-output harness: the test consumes compiler-emitted XHTML via environment-provided fixtures and validates user-facing diagnostic structure.

## Risks
- The HTML validation is schema-sensitive; changes to emitted class names, DOM nesting, or quoting style can fail the test even when the text diagnostic is still acceptable.

## Test/Build Signals
- Harness directives found: `dg-error "expected ';' before '.' token" `.
- Size signal: 104 source line(s), 2 named function definition(s), 0 loop(s), 0 conditional(s).
