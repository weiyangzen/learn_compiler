# Research: sources/bpf-next/rust/helpers/property.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/property.c`
Purpose: Exposes `fwnode_handle_put()`.

Important symbols/configuration: `rust_helper_fwnode_handle_put`.

Dependencies/integration: Needed for Rust wrappers owning firmware-node references.

Risks: Pure lifetime/refcount concern.

Study notes: Very small ownership bridge.
