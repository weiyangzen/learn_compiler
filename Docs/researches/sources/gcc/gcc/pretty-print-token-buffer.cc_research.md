# Research: sources/gcc/gcc/pretty-print-token-buffer.cc

## Purpose
This implementation captures GCC pretty-printer output as a persistent token stream rather than immediate text. It gives diagnostics code a way to format once, store the structured result, replay it later through another `pretty_printer`, or flatten it into plain text for logging and tests.

## Important APIs/Data Structures
- `copying_token_printer`: a `token_printer` implementation that deep-copies a `pp_token_list` into a destination obstack and token list.
- `pretty_print_token_buffer::pretty_print_token_buffer(const char *gmsgid, va_list *args)`: formats a message through the normal pretty-print pipeline, but swaps in `copying_token_printer` so phase-3 token emission is captured instead of written.
- `pretty_print_token_buffer::to_string() const`: converts stored tokens into plain text, deliberately dropping colors and URL markup while preserving quotes and event ids.
- `pp_token_buffer_element::add_to_phase_2(pp_markup::context &ctxt)`: replays captured tokens back into another formatting operation as a `%e` element.
- Core owned state is `std::unique_ptr<auto_obstack> m_obstack` plus `pp_token_list m_tokens`; the obstack owns all copied strings referenced by the token list.

## Control Flow
The capture constructor builds a temporary `pretty_printer`, disables direct stream output, installs `copying_token_printer`, and calls `pp_format` followed by `pp_output_formatted_text`. That means it reuses the same 3-phase formatting pipeline as ordinary diagnostics: parse/chunk format string, expand arguments into tokens, then emit tokens.

Replay runs through `pp_token_buffer_element::add_to_phase_2`. It iterates the saved token list and translates each token kind into phase-2 markup operations: `pp_string` for text, `begin_highlight_color`/`end_highlight_color` for color tokens, quote and URL boundaries, and `add_event_id` for path event labels. `custom_data` is treated as unreachable because saved buffers are expected to have had custom tokens resolved before capture.

`to_string()` is the lossy path: it walks the same token list but emits only user-visible textual content. Quote markers are converted to `open_quote`/`close_quote`, event ids become `(N)`, and non-text markup is ignored.

## Dependencies
- Includes `pretty-print.h` and `pretty-print-token-buffer.h` for the printer/token interfaces.
- Depends on GCC obstacks (`auto_obstack`, `obstack_grow`, `XOBFINISH`) for compact lifetime management of copied token payloads.
- Uses `intl.h` quote globals (`open_quote`, `close_quote`) when flattening to text.
- Uses `selftest.h` for in-file unit coverage under `CHECKING_P`.

## Integration Points
- Integrates at the `token_printer` extension point provided by `pretty_printer`.
- Exposes `pp_token_buffer_element` as a `pp_element` implementation for `%e` formatting in later diagnostic passes.
- Preserves structural diagnostic markup well enough to be replayed into contexts that may choose different final output behavior, including quoting, highlighting, URLs, and event ids.

## Risks
- `custom_data` tokens are assumed to have been eliminated before capture/replay; if new formatter paths leave them in the stream, this code aborts via `gcc_unreachable()`.
- `to_string()` is intentionally lossy. Callers that expect exact terminal output, color escapes, or hyperlink escapes will not get them.
- Token payload copying depends on obstack-backed string lifetime matching `m_tokens`; moving the buffer is supported, copying is explicitly forbidden.

## Test/Build Signals
- `test_empty()` verifies replay of an empty buffer through `%e`.
- `test_print()` verifies token-by-token capture of quoted strings and successful replay into another format string.
- `pretty_print_token_buffer_cc_tests()` registers both tests under `CHECKING_P`, which is the primary correctness signal visible in this file.
