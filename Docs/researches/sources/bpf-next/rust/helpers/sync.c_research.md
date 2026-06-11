# Research: sources/bpf-next/rust/helpers/sync.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/sync.c`
Purpose: Exposes lockdep key registration/unregistration.

Important symbols/configuration: `rust_helper_lockdep_register_key`, `rust_helper_lockdep_unregister_key`.

Dependencies/integration: Used by Rust synchronization primitives to participate in lockdep.

Risks: Lifetime mismatch of lock class keys can poison lockdep metadata.

Study notes: Very small but important for debug correctness.
