# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.h`
- Purpose: shared BACO command definitions and executor prototypes.
- Important symbols/configuration: `enum baco_cmd_type`, `struct baco_cmd_entry`, `struct soc15_baco_cmd_entry`, plus prototypes for `baco_program_registers()` and `soc15_baco_program_registers()`.
- Dependencies: includes `hwmgr.h` for `pp_hwmgr`.
- Integration role: this header defines the mini-DSL used by all BACO table files.
- Risks: include guard is misspelled as `__COMMON_BOCO_H__`; it still works locally but is an obvious typo to keep in mind during search/refactor work.
- Study notes: the command struct fields map directly onto `common_baco.c`’s interpreter logic; `timeout` is reused as a delay duration for delay commands.
