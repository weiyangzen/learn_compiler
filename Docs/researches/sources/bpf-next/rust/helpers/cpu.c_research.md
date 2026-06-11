# Research: sources/bpf-next/rust/helpers/cpu.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/cpu.c`
Purpose: Exposes `raw_smp_processor_id()` to Rust.

Important symbols/configuration: `rust_helper_raw_smp_processor_id`.

Dependencies/integration: Uses `linux/smp.h`.

Risks: Same caveats as C: calling in migratable/preemptible context can be semantically wrong.

Study notes: Very thin, but concurrency semantics matter.
