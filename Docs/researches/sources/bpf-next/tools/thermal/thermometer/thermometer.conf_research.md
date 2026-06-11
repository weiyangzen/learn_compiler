# Research: sources/bpf-next/tools/thermal/thermometer/thermometer.conf

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/thermometer/thermometer.conf`
- Purpose: example/default libconfig snippet selecting thermal zones to monitor.
- Important symbols/config: one `thermal-zones` entry matching `cpu[0-9]-thermal` with `polling = 100`.
- Integration role: drives `configuration_init()` matching logic in `thermometer.c`.
- Risks: only one regex is defined; unmatched zones are ignored unless no config is provided and wildcard fallback is used.
- Study notes: polling values are milliseconds, matching `thermometer_start()` timer setup.
