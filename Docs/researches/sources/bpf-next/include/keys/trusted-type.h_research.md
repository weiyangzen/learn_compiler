# Research: sources/bpf-next/include/keys/trusted-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/trusted-type.h`
Core trusted-keys definitions. It sets key/blob size limits, defines `trusted_key_payload`, option parsing state in `trusted_key_options`, the backend vtable `trusted_key_ops`, source registration structure, and a debug-only payload dump helper gated by `TRUSTED_DEBUG`. Risks: compile-time size limits vary with `CONFIG_TRUSTED_KEYS_PKWM`, and backend implementations must obey the payload/blob contract exactly.
