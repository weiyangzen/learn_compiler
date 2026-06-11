# Research: sources/bpf-next/net/sctp/Kconfig

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/Kconfig`
Purpose: defines kernel configuration for SCTP core support, debugging, default cookie HMAC policy, and socket diagnostics.

Important symbols/configuration:
- `IP_SCTP` is the main tristate; depends on `INET` and selects SHA1/SHA256 crypto libs, CRC32C, and UDP tunnel support.
- `SCTP_DBG_OBJCNT` enables `/proc/net/sctp/sctp_dbg_objcnt`.
- Choice block selects default cookie authentication method: `SCTP_DEFAULT_COOKIE_HMAC_SHA256` or `..._NONE`.
- `INET_SCTP_DIAG` is enabled with `INET_DIAG`.

Dependencies:
- Core IP stack, crypto libs, procfs, inet_diag.

Integration role:
- Controls which SCTP source objects are compiled and which auth/debug features are reachable at runtime.

Risks:
- `..._NONE` weakens cookie authentication default.
- Debug object counting adds instrumentation and proc exposure.

Study notes:
- Map these symbols directly to conditional objects in `net/sctp/Makefile`.
