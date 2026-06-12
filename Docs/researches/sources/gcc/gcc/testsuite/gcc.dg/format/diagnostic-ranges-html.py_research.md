# Research: sources/gcc/gcc/testsuite/gcc.dg/format/diagnostic-ranges-html.py

## Purpose
This pytest helper validates the experimental HTML diagnostic emitted by `diagnostic-ranges.c`. Instead of invoking GCC itself, it inspects the generated DOM and checks that quoted text and underline annotations retain the expected highlight classes.

## Important APIs/Data Structures
Primary local entry points: `html_tree`, `assert_highlighted_text`, `test_message`, `test_annotations`. Imported Python helpers/modules: `htmltest`, `pytest`. Pytest integration markers: `pytest.fixture`.

## Control Flow
The fixture loads an HTML tree from the test environment, and each test walks to a specific diagnostic node before asserting tag names, CSS classes, and highlighted text fragments. There is no branching beyond the staged DOM traversal; failures come from mismatched structure or color-class assignments.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Python-side dependencies include `htmltest`, `pytest`.

## Integration Points
It integrates directly with the `dg-final { run-html-pytest ... }` hook emitted by `diagnostic-ranges.c`, making the HTML verifier part of the same testsuite outcome as the C diagnostic producer.

## Risks
Format tests span many language modes and extension dialects; new standards support or libc-compatibility changes can invalidate old assumptions in subtle ways.

## Test/Build Signals
The file itself is not a compiler input; its pass/fail signal comes from pytest assertions over the generated HTML DOM.
