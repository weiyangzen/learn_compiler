# Research: sources/bpf-next/include/dt-bindings/clock/s5pv210-audss.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/s5pv210-audss.h`
Small Samsung audio-subsystem binding exposing mux, divider, and gate IDs plus `AUDSS_MAX_CLKS`. Comments explicitly say the IDs are shared by DTS and the AUDSS driver, so this is a tight ABI surface with low complexity but no tolerance for renumbering.
