# Research: sources/gcc/gcc/pretty-print-token-buffer.h

## Purpose
This header declares the small capture-and-replay layer that sits on top of GCC's generic pretty-printing system. Its job is to preserve pretty-printer output as tokens so diagnostics can defer final rendering or embed previously formatted material into later formatting calls.

## Important APIs/Data Structures
- `class pretty_print_token_buffer`
  - Default constructor creates an empty token buffer.
  - Formatting constructor `pretty_print_token_buffer(const char *gmsgid, va_list *args)` captures a formatted message.
  - Move constructor is enabled; copy construction is deleted to avoid accidental duplication of obstack-owned token storage.
  - `std::string to_string() const` exposes a plain-text view.
  - `dump(FILE *)` exposes token-level debugging.
- `std::unique_ptr<auto_obstack> m_obstack`: owns storage for token payload strings.
- `pp_token_list m_tokens`: the captured structured output.
- `class pp_token_buffer_element : public pp_element`
  - Wraps a `const pretty_print_token_buffer &`.
  - Overrides `add_to_phase_2(pp_markup::context &ctxt)` so `%e` expansion can replay stored tokens back into the pretty-print pipeline.

## Control Flow
The header describes a two-stage usage model. First, a caller creates `pretty_print_token_buffer`, usually from a format string and varargs, which captures tokens. Second, the caller either flattens the buffer with `to_string()` or wraps it in `pp_token_buffer_element` so the buffer can participate in another formatting pass.

`pp_token_buffer_element` is specifically designed for phase-2 integration, not direct string concatenation. That matters because phase-2 still retains structured markup such as quote boundaries and URL regions.

## Dependencies
- Includes `pretty-print-format-impl.h` for `pp_element`.
- Includes `auto-obstack.h` for storage ownership.
- Includes `pretty-print-markup.h` for `pp_markup::context` and markup-phase replay types.
- Relies on `pp_token_list` and token types declared through the pretty-print subsystem.

## Integration Points
- `%e` formatting is the main integration point: other diagnostics code can inject a captured token buffer into a later message without reparsing user-visible text.
- The header complements `pretty-print.h` rather than replacing it; it is an auxiliary facility for deferring output and preserving markup structure.

## Risks
- Lifetime is reference-sensitive: `pp_token_buffer_element` stores a reference, so the underlying `pretty_print_token_buffer` must outlive the formatting call that replays it.
- Because copy construction is deleted, callers must plan ownership explicitly; APIs that assume copyable value objects will not compose directly.
- The plain-text `to_string()` contract is intentionally narrower than full token replay, so callers need to choose the correct output path.

## Test/Build Signals
- The header itself has no executable tests, but its declared APIs are exercised by selftests in `pretty-print-token-buffer.cc`.
- The deleted copy constructor and explicit move support are compile-time signals that storage ownership is intentional and constrained.
