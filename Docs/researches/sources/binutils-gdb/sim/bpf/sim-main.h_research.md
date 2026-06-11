# Research: sources/binutils-gdb/sim/bpf/sim-main.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/bpf/sim-main.h`
- Purpose: minimal BPF simulator umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: provides the conventional per-target `sim-main.h` include point expected by simulator sources.
- Risks: no BPF-specific declarations here, so target code depends directly on other headers for most functionality.
- Study notes: intentionally thin compared with CGEN targets whose `sim-main.h` often layers more generated state.
