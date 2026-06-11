# Research: sources/bpf-next/tools/perf/ui/browsers/map.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/map.h`
Purpose: tiny public interface for the map browser.

Important symbols/configuration: declares `int map__browse(struct map *map);`.

Dependencies/integration: lets other UI modules open the symbol/map-details browser.

Risks: none in the header itself.

Study notes: this is the entry point used from histogram popup actions.
