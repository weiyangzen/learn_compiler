# Research: sources/gcc/gcc/tree-pretty-print-markup.h

## Purpose

`tree-pretty-print-markup.h` defines small markup-aware wrapper elements for printing GCC `tree` types inside diagnostics. Its role is not to implement the generic tree pretty-printer itself, but to adapt type rendering into the newer `pp_markup` pipeline with quoting and semantic highlight colors for "expected" versus "actual" types.

## Important APIs/Data Structures

- Namespace: `pp_markup`
- `class element_quoted_type : public element`
  - Stores:
    - `tree m_type`
    - `const char *m_highlight_color`
  - Overrides `add_to_phase_2(context &ctxt)`.
  - Declares `print_type(context &ctxt)`, which is the hook responsible for rendering the stored `tree` type into the markup context.
- `class element_expected_type : public element_quoted_type`
  - Hard-wires `highlight_colors::expected`.
- `class element_actual_type : public element_quoted_type`
  - Hard-wires `highlight_colors::actual`.
- Included dependencies expose the contract:
  - `pretty-print-markup.h` provides `element` and `context`.
  - `diagnostic-highlight-colors.h` provides semantic color constants.

## Control Flow

- The file's operational path is narrow and centered on `element_quoted_type::add_to_phase_2`.
  - It starts a quote in the output context.
  - It starts the configured highlight color.
  - It delegates actual type rendering to `print_type(ctxt)`.
  - It ends the highlight and closes the quote.
- `element_expected_type` and `element_actual_type` do not add new behavior. They specialize only the constructor-time color selection, so the runtime flow is identical to `element_quoted_type`.
- The actual implementation body of `print_type(context &ctxt)` is not present in this header and is not visible in the allowed source set, so this file defines the interface and presentation contract rather than the full rendering algorithm.

## Dependencies

- `pretty-print-markup.h`
  - Base `pp_markup::element`
  - Markup `context`
- `diagnostic-highlight-colors.h`
  - `highlight_colors::expected`
  - `highlight_colors::actual`
- GCC `tree` type
  - Used as stored payload in `m_type`

## Integration Points

- Intended for diagnostic/reporting paths that already use the `pp_markup` multi-phase rendering system rather than raw `pretty_printer` calls.
- Bridges tree-type printing into semantically highlighted diagnostics, most likely for mismatch messages where "expected type" and "actual type" need consistent styling.
- Couples loosely to the rest of tree pretty-printing: this file knows it needs to print a `tree` type, but delegates the concrete formatting logic to `print_type`.

## Risks

- Header/implementation split is significant here. If the out-of-line `print_type` implementation diverges from the assumptions in this header, callers still compile but diagnostics may be inconsistent.
- The abstraction is intentionally narrow: it assumes quoting and a single color span are always the right presentation shape for type output.
- Because the color is a raw `const char *`, correctness depends on callers using valid highlight-color tokens supplied by GCC's diagnostic layer.
- The header alone does not show any fallback behavior for null, malformed, or unusual `tree` types; that risk is pushed into the hidden `print_type` implementation.

## Test/Build Signals

- This file is entirely declarative and inline except for `print_type`, so build signals are primarily compile-time:
  - inheritance from `element`
  - override correctness for `add_to_phase_2`
  - availability of `highlight_colors::*`
- There are no local debug dumps or self-tests in the header.
- Successful integration depends on another translation unit providing `element_quoted_type::print_type(context &ctxt)`; otherwise linkage will fail.
