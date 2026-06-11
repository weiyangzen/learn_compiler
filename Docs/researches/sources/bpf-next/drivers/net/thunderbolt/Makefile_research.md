# Research: sources/bpf-next/drivers/net/thunderbolt/Makefile

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/thunderbolt/Makefile`
Purpose: build rules for the Thunderbolt/USB4 networking driver.

- Important symbols/config: `thunderbolt_net-objs := main.o trace.o`; `CFLAGS_trace.o := -I$(src)` for tracepoint include path resolution.
- Integration role: packages runtime logic and tracepoint instantiation into a single module.
- Risks: tracepoint generation depends on include-path setup; that explains the special CFLAGS.
- Study notes: small but confirms `trace.c` exists solely to materialize tracepoints.
