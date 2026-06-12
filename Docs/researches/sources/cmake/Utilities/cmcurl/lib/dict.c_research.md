# Research: sources/cmake/Utilities/cmcurl/lib/dict.c

## Purpose
Implements the `DICT` protocol handler for libcurl. It parses `file://`-style path segments into DICT commands, escapes words per RFC 2229, sends the command exchange, and hands the socket over to the normal receive path.

## Important APIs/data structures
- `unescape_word(const char *input)`: escapes DICT control characters by prefixing `\`.
- `sendf(struct Curl_easy *data, const char *fmt, ...)`: protocol-local send loop using `Curl_xfer_send`.
- `dict_do(struct Curl_easy *data, bool *done)`: main protocol do-phase.
- `Curl_protocol_dict`: protocol vtable registration.

## Control flow
- `dict_do()` URL-decodes `data->state.up.path` with `REJECT_CTRL`.
- It matches the decoded path against `MATCH` aliases, `DEFINE` aliases, or a raw command path.
- For `MATCH`, it splits `word:database:strategy:nthdef`, substitutes protocol defaults (`!`, `.`, `"default"`), escapes the word, sends `CLIENT`, `MATCH`, and `QUIT`, then enables receive processing with `Curl_xfer_setup_recv`.
- For `DEFINE`, it similarly parses `word:database:nthdef`, sends `DEFINE`, and switches to receive mode.
- For the fallback branch, it strips the first `/`, rewrites `:` as spaces, sends the command verbatim, and switches to receive mode.
- All branches unconditionally set `*done = TRUE` because the connect/do split is minimal for this protocol.

## Dependencies
- `urldata.h` and `transfer.h` for handle and transfer state.
- `escape.h` for `Curl_urldecode`.
- `curl_trc.h` for debug output and `Curl_debug`.
- `Curl_xfer_send` / `Curl_xfer_setup_recv` transport helpers.

## Integration points
- Registered as `Curl_protocol_dict` and selected by the URL machinery for `dict://`.
- Uses `LIBCURL_NAME` and `LIBCURL_VERSION` in the client greeting.
- Delivers the actual server response through the standard receive pipeline after setup.

## Risks
- Parsing is destructive on the decoded path buffer, so subtle delimiter edge cases can change semantics.
- `nthdef` is parsed to satisfy RFC 2229 syntax expectations but is not actually used in command emission.
- The helper named `unescape_word()` is semantically an escaper, which is easy to misread during maintenance.

## Test/build signals
- Entire file is excluded by `CURL_DISABLE_DICT`.
- Straight-line command synthesis makes it suitable for protocol unit tests that assert emitted wire text for each path form.
