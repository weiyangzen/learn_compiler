# Research: sources/bpf-next/include/linux/regulator/arizona-micsupp.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/arizona-micsupp.h`
Purpose: same pattern as `arizona-ldo1.h`, but for the Arizona microphone-supply regulator. The only exposed datum is `init_data`.

Study notes: tiny board-data shim; real semantics are in the driver and regulator core.
