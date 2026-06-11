# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_ids_map_extended.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_ids_map_extended.h`
- Purpose: auto-generated mapping table from fabric-controller event IDs to CPU-visible interrupt IDs plus validity/name metadata.
- Important symbols/config: `struct gaudi_async_events_ids_map { int fc_id; int cpu_id; int valid; char name[64]; }`; static `gaudi_irq_map_table[]` enumerates every `fc_id`, marking unused slots with `valid = 0` and empty names.
- Dependencies: relies only on basic C types; semantically tied to `gaudi_async_events.h`.
- Integration role: translation layer for interrupt/event presentation, likely used when decoding raw FC interrupt IDs into CPU interrupt groups and readable names.
- Risks: many different `fc_id` values intentionally collapse onto one `cpu_id` for grouped handling, so consumers must not assume 1:1 mapping; table is `static` in a header, which duplicates storage into each translation unit that includes it; any divergence from `gaudi_async_events.h` would be hard to notice.
- Study notes: grouped `cpu_id`s expose interrupt fan-in policy, e.g. all TPC SERR events map to one CPU interrupt, all SRAM SERR/DERR groups collapse similarly.
