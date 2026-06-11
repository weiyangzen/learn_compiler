# Research: sources/bpf-next/drivers/fpga/dfl-fme.h

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme.h`
- Purpose: shared internal header for FME split drivers.
- Important symbols: `struct dfl_fme` holds child manager plus bridge/region lists; extern declarations expose PR, error, and perf feature ops/tables.
- Dependencies/integration: included by FME main, PR, and error/perf code.
- Study notes: the header shows that FME private state is mainly orchestration metadata; actual register-level logic lives in subfeature translation units.
- Risks: list lifecycle is managed across multiple feature init/uinit paths, so ordering assumptions matter.
