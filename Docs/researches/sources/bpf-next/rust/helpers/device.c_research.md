# Research: sources/bpf-next/rust/helpers/device.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/device.c`
Purpose: Exposes driver-managed cleanup and device drvdata/name helpers.

Important symbols/configuration: `rust_helper_devm_add_action`, `rust_helper_devm_add_action_or_reset`, `rust_helper_dev_get_drvdata`, `rust_helper_dev_set_drvdata`, `rust_helper_dev_name`.

Dependencies/integration: Key bridge for Rust device/driver abstractions.

Risks: Callback signatures and drvdata typing are raw/unsafe. `devm_*` actions are lifecycle-critical.

Study notes: This helper set is central for building idiomatic Rust driver wrappers.
