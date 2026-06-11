# Research: sources/bpf-next/drivers/net/fddi/Makefile

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/fddi/Makefile`
- Purpose/integration: wires FDDI configuration symbols to build outputs: `defxx.o`, `defza.o`, and the `skfp/` subdirectory.
- Important symbols/config: straightforward `obj-$(CONFIG_...)` mappings; `SKFP` is a subdir, unlike the DEC single-object drivers.
- Study notes/risks: no ordering or special rules are visible here; ABI/behavioral details live outside this subset.
