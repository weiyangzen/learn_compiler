# Research: sources/bpf-next/tools/thermal/thermometer/Makefile

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/thermometer/Makefile`
- Purpose: builds the `thermometer` utility against `libthermal_tools` and `libconfig`.
- Important symbols/config: local include of `tools/thermal/lib`, runtime link against `-lthermal_tools -lconfig`, target name `thermometer`.
- Integration role: build recipe for the polling-based capture tool.
- Risks: like `thermal-engine`, it is a simple single-file link rule without dependency generation.
- Study notes: version macro `0.0.1` is compiled in and used by the program.
