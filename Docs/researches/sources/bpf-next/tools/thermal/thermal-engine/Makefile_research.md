# Research: sources/bpf-next/tools/thermal/thermal-engine/Makefile

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/thermal-engine/Makefile`
- Purpose: builds the `thermal-engine` executable against `libthermal_tools`, `libthermal`, `libconfig`, and libnl.
- Important symbols/config: include paths for thermal lib and thermal UAPI headers; link flags to both local thermal libraries.
- Dependencies: successful prior build of `tools/thermal/lib` and `tools/lib/thermal`.
- Integration role: standalone app build recipe.
- Risks: manual single-rule build omits dependency generation and assumes library search paths are valid at runtime/link time.
- Study notes: version is embedded via `-D VERSION=\"0.0.1\"`, though the C file shown does not use it.
