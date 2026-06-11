# Research: sources/bpf-next/net/8021q/vlanproc.h

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlanproc.h`
- Purpose: header for optional procfs integration.
- Important symbols: declarations of `vlan_proc_*` functions and CONFIG_PROC_FS stubs.
- Dependencies: conditional on procfs config.
- Integration role: lets main VLAN code call proc helpers unconditionally.
- Risks: none.
- Study notes: stub macros preserve call sites without extra ifdefs.
