# Research: sources/cmake/Utilities/cmcurl/lib/protocol.c

## Purpose
`protocol.c` is the central registry of URI schemes known to this libcurl build. It binds lowercase scheme names to protocol implementations, default ports, family relationships, and capability flags, and provides lookup helpers used during URL parsing and connection setup.

## Important APIs/Data Structures
- Each `const struct Curl_scheme` instance describes one scheme such as `http`, `https`, `pop3`, `ldap`, or `rtsp`.
- `Curl_getn_scheme` performs the actual scheme lookup using a generated hash table.
- `Curl_get_scheme` is the convenience wrapper for NUL-terminated strings.
- Scheme records encode protocol bit, family bit, flags like `PROTOPT_SSL`, `PROTOPT_CONN_REUSE`, and `PROTOPT_NOURLQUERY`, plus the default port and optional `Curl_protocol` implementation pointer.

## Control Flow
- The file is mostly static data definitions, one per scheme.
- At runtime `Curl_getn_scheme` hashes an input scheme of length 1-7, indexes into a 47-entry generated table, then confirms the candidate with case-insensitive comparison.
- `Curl_get_scheme` delegates to `Curl_getn_scheme` after computing `strlen`.

## Dependencies
- Pulls in every protocol header needed for scheme-to-handler linkage: HTTP, FTP, LDAP, POP3, RTSP, SMTP, IMAP, TFTP, SSH, WS, and others.
- Uses `strcase.h` for `Curl_raw_tolower` and `curl_strnequal`.

## Integration Points
- URL parsing and connection setup call `Curl_get_scheme` to turn a textual scheme into protocol metadata.
- The `Curl_scheme_*` objects are referenced directly elsewhere when code needs to switch scheme identity, for example protocol upgrades.
- Build flags determine whether each scheme has a live handler pointer or a `NULL`/`ZERO_NULL` placeholder.

## Risks
- The hash table in `Curl_getn_scheme` is hand-copied/generated; if a scheme list changes without regenerating the table, lookups can silently fail or collide.
- Scheme flags are behavioral policy. Wrong `PROTOPT_*` combinations change reuse, proxying, credential handling, or URL validation across the whole stack.
- Some schemes remain "known" even when disabled, with `run == NULL`; call sites must distinguish known-from-implemented correctly.

## Test/Build Signals
- Behavior is highly build-sensitive because handler pointers are conditioned on `CURL_DISABLE_*`, `USE_SSL`, `USE_SSH`, and SMB feature macros.
- There are no direct unit hooks in this file; validation comes from URL parsing, scheme negotiation, and broad protocol integration coverage.
