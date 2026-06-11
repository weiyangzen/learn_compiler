# Research: sources/bpf-next/rust/helpers/cred.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/cred.c`
Purpose: Exposes credential refcount helpers.

Important symbols/configuration: `rust_helper_get_cred`, `rust_helper_put_cred`.

Dependencies/integration: Wraps `linux/cred.h`.

Risks: Straight lifetime/refcount concerns; Rust side should turn these into owned/borrowed credential types.

Study notes: Minimal but foundational for security-sensitive ownership.
