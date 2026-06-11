# Research: sources/bpf-next/rust/helpers/jump_label.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/jump_label.c`
Purpose: Provides `static_key_count` helper only when not already available inline via `CONFIG_JUMP_LABEL`.

Important symbols/configuration: `rust_helper_static_key_count` under `!CONFIG_JUMP_LABEL`.

Dependencies/integration: Jump-label/statickey support for Rust.

Risks: Surface changes with config; helper only exists in the fallback case.

Study notes: This pattern shows how helpers sometimes exist specifically to compensate for inline-only C implementations.
