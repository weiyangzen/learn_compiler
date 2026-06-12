# Research: sources/cmake/Utilities/cmcurl/lib/vssh/vssh.c

## Purpose

This file provides SSH-backend-neutral helpers for cmcurl's virtual SSH layer. It handles verbose state-name reporting, canonical state transitions, remote-path normalization for SCP/SFTP URLs and quote commands, and HTTP-style range parsing for SSH-backed downloads.

## Important APIs and Data Structures

- `Curl_ssh_statename()` maps `sshstate` enum values to readable strings when `CURLVERBOSE` is enabled.
- `Curl_ssh_set_state()` is the shared state-transition helper used by both SSH backends. It emits a trace on transitions and then writes the new `ssh_conn->state`.
- `Curl_getworkingpath()` decodes the request path from `data->state.up.path` and rewrites `/~/...` semantics differently for SCP and SFTP.
- `Curl_get_pathname()` parses a pathname argument from SFTP quote commands, handling quotes, backslash escapes, whitespace trimming, and `/~/` home-directory expansion.
- `Curl_ssh_range()` parses byte ranges for SSH downloads and computes validated `start` and `size` values against a known file size.

## Control Flow

1. In verbose builds, `Curl_ssh_statename()` uses a static string table synchronized with `SSH_LAST` and asserts the table length matches the enum.
2. `Curl_ssh_set_state()` is intentionally the only shared mutation point for `ssh_conn->state`; when verbose tracing is enabled it logs the old and new states before storing the value.
3. `Curl_getworkingpath()` URL-decodes the request path, then applies special handling for home-relative addressing:
   - SCP strips a leading `/~/`.
   - SFTP expands `/~` or `/~/...` against the discovered remote home directory.
4. `Curl_get_pathname()` parses quote-command arguments, supporting both quoted and unquoted forms. It rejects malformed escapes, empty quoted paths, overly large tokens, and missing content with `CURLE_QUOTE_ERROR` or `CURLE_TOO_LARGE`.
5. `Curl_ssh_range()` parses `from-to` syntax, supports suffix ranges like `-N`, clamps open-ended ranges to file size, and validates start/end ordering before returning `startp` and `sizep`.

## Dependencies

- Built only under `USE_SSH`.
- Depends on shared SSH definitions from `vssh/ssh.h` and public declarations from `vssh/vssh.h`.
- Uses libcurl helpers from `curlx/strparse.h`, `escape.h`, `curl_trc.h`, and dynamic-buffer helpers.
- Requires `struct Curl_easy`, `struct ssh_conn`, and URL-parsing state provided by internal libcurl headers.

## Integration Points

- `Curl_ssh_set_state()` is used by both backend implementations as the canonical state-transition API, which keeps logging behavior consistent across libssh and libssh2.
- `Curl_getworkingpath()` and `Curl_get_pathname()` are shared by SFTP/SCP transfer and quote-command logic in the backend files.
- `Curl_ssh_range()` feeds resume/range handling in SSH download paths, allowing SSH transfers to align with libcurl's generic range option semantics.
- The verbose name table here must stay synchronized with the `sshstate` enum in `ssh.h`, making this file a direct companion to the shared header.

## Risks

- The state-name table and `SSH_LAST` enum must evolve together. If they diverge, verbose traces become misleading or assertions fail.
- Path rewriting around `/~` semantics is protocol-specific and easy to get subtly wrong for edge cases such as root home directories or missing trailing slashes.
- `Curl_get_pathname()` implements its own lightweight parsing rules for quote commands. Malformed escape handling or whitespace edge cases can cause surprising `CURLE_QUOTE_ERROR` failures.
- Range parsing assumes a known remote file size and has to defend against overflow and inverted ranges; mistakes here would surface as incorrect partial-download behavior.

## Test and Build Signals

- `DEBUGASSERT(CURL_ARRAYSIZE(names) == SSH_LAST)` is an internal consistency check for the enum-to-string mapping.
- Verbose SSH builds produce transition logs like `[%s] -> [%s]`, which are the main runtime signal that shared state management is working.
- Error returns are normalized and specific: path parsing reports `CURLE_QUOTE_ERROR` or `CURLE_TOO_LARGE`, while range parsing reports `CURLE_RANGE_ERROR` and emits explanatory `failf()` messages for invalid offsets.
- The file's small exported surface in `vssh.h` is a build signal that these helpers are intended to be shared infrastructure rather than a backend in themselves.
