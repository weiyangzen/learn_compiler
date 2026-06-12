# Research: sources/gcc/gcc/pretty-print-urlifier.h

## Purpose
This header defines the abstract hook that allows GCC's pretty-printer to attach hyperlinks to quoted text after formatting. It separates "find a URL for this quoted payload" from the rest of the formatting pipeline.

## Important APIs/Data Structures
- `class urlifier`
  - Virtual destructor for polymorphic cleanup.
  - Pure virtual `char *get_url_for_quoted_text(const char *p, size_t sz) const = 0;`

The contract implies that implementations inspect a quoted text span and may return a URL string for it. The returned type is raw `char *`, so ownership and allocation discipline matter to callers and implementers.

## Control Flow
The header only declares the hook, but its role in the wider pipeline is clear: formatting first produces a token list with quote boundaries, then later code may consult a `urlifier` to decide whether quoted text should be wrapped in begin/end URL tokens.

Because the hook is abstract and text-span-based, the pretty-printer can remain generic while front ends or diagnostic subsystems provide domain-specific link generation.

## Dependencies
- No direct includes beyond the include guard; it is intentionally minimal.
- Depends only on basic C++ types already available where included (`size_t`, virtual dispatch).

## Integration Points
- `pp_output_formatted_text(..., const urlifier * = nullptr)` in the pretty-print subsystem is the main consumer.
- `pp_token_list::apply_urlifier` in the implementation layer uses this interface to rewrite quoted text regions into URL-marked token sequences.
- Diagnostic producers can supply custom implementations without changing formatter internals.

## Risks
- Ownership of the returned `char *` is not documented in this header; callers and implementers must agree on allocation/free conventions established elsewhere in the pretty-print code.
- The interface only sees quoted text slices, so URL generation cannot directly inspect richer AST or diagnostic context unless the implementation captures that context out of band.
- Because the hook is optional, callers must handle both linked and non-linked output consistently.

## Test/Build Signals
- No tests live in this header.
- Its correctness is indirectly signaled by URL-related selftests in `pretty-print.cc`, which exercise the pretty-print pipeline paths that consume a `urlifier`.
