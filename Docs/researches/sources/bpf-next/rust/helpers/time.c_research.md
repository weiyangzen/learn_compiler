# Research: sources/bpf-next/rust/helpers/time.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/time.c`
Purpose: Exposes sleep/delay and ktime conversion helpers.

Important symbols/configuration: `fsleep`, `ktime_get_real/boottime/clocktai`, `ktime_to_us/ms`, `udelay`.

Dependencies/integration: Rust timing code can use these without relying on inline C APIs.

Risks: Sleep vs busy-wait differences are significant; misuse affects latency and context safety.

Study notes: The split between `fsleep` and `udelay` is the main behavioral distinction.
