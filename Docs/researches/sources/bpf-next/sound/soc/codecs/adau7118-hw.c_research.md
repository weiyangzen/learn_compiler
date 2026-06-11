# Research: sources/bpf-next/sound/soc/codecs/adau7118-hw.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau7118-hw.c`
Purpose: standalone hardware-mode platform wrapper for ADAU7118.

Important symbols/configuration: `adau7118_probe_hw()` calls `adau7118_probe(dev, NULL, true)`, signaling “hardware mode” with no regmap/software register access.

Dependencies/integration: depends on `adau7118.c` to branch on `hw_mode` and expose a reduced topology.

Risks: because `map` is `NULL`, the common core must never touch regmap paths in `hw_mode`; the current code does branch accordingly.

Study notes: this file exists solely to reuse the same core in a strap-configured/no-control-bus deployment.
