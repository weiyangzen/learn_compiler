# Research: sources/bpf-next/drivers/pinctrl/devicetree.h

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/devicetree.h`
Small internal header that gates DT support on `CONFIG_OF`, exposing `pinctrl_dt_to_map()`, `pinctrl_dt_free_maps()`, and the indexed-argument parsers, or returning `-ENODEV`/no-op stubs without OF. Its role is purely integration plumbing between `core.c` and controller-specific DT map code; the study point is that pinctrl core is deliberately buildable without OF, so callers must tolerate these stubbed paths.
