# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.h`
- Purpose: declares the public self-test API and documents each entry point briefly.
- Important symbols: prototypes for the five self-test functions.
- Dependencies: only basic types plus external `struct qed_dev` declaration from included users.
- Integration role: interface header for whichever layer exposes or invokes self-tests.
- Risks: comments describe generic “Perform X test” behavior without the implementation nuance visible in `.c`, especially for heartbeat-backed tests.
- Study notes: this header is conventional and thin; the key value is the stable API surface rather than extra configuration.
