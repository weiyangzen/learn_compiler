# Research: sources/cmake/Utilities/cmcurl/lib/curlx/strparse.c

## Purpose
- Implements a lightweight string-slice parsing toolkit for token, quoted-string, blank-skipping, and bounded numeric parsing tasks.

## Important APIs/Data Structures
- Operates on `struct Curl_str { const char *str; size_t len; }`.
- Public helpers include assignment/trim functions, token extractors (`curlx_str_until`, `curlx_str_word`, `curlx_str_untilnl`, `curlx_str_quotedword`, `curlx_str_cspn`), pointer movers (`curlx_str_single`, `curlx_str_singlespace`, `curlx_str_nudge`, `curlx_str_passblanks`), comparisons, and numeric parsers (`curlx_str_number`, `curlx_str_hex`, `curlx_str_octal`, `curlx_str_numblanks`).
- Exposes `curlx_hexasciitable[]` and `curlx_hexval`.

## Control Flow
- Most token functions advance the caller-owned input pointer while returning a non-owning `Curl_str` slice and a small integer status code such as `STRE_OK`, `STRE_SHORT`, or `STRE_BIG`.
- Numeric parsing is centralized in `str_num_base`, which validates digits per base, accumulates into `curl_off_t`, and performs overflow checks against a caller-supplied maximum.
- Quote parsing honors backslash-escaped quotes by consuming the backslash as part of scanning but returning the interior slice without outer quotes.

## Dependencies
- Depends on `curlx/strparse.h`.
- When built with libcurl proper, case-insensitive comparison uses `curl_strnequal`.

## Integration Points
- Used by configuration and protocol parsers, including the tracing configuration parser in `curl_trc.c`.
- The slice-based design avoids temporary allocations during parsing.

## Risks
- Returned `Curl_str` values are non-owning views into the original buffer, so caller lifetime management matters.
- Numeric parsing intentionally rejects prefixes like `0x` and does not handle signed values.
- The small integer status-code API is compact but easy to misuse if callers do not distinguish the different failure reasons.

## Test/Build Signals
- Parsing behavior is deterministic and well-suited to unit tests for tokens, quotes, overflow, and pointer advancement.
- No direct unittest marker is present, but this file underpins config parsing in other modules.

