# Research: sources/bpf-next/rust/helpers/poll.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/poll.c`
Purpose: Exposes `poll_wait()` to Rust file operations.

Important symbols/configuration: `rust_helper_poll_wait`.

Dependencies/integration: Needed for Rust `poll` implementations over wait queues.

Risks: Requires correct `poll_table` and wait-queue lifetime management.

Study notes: Inclusion of `linux/export.h` is unusual but not otherwise explained here.
