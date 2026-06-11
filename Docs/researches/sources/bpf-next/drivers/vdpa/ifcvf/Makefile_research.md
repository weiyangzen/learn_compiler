# Research: sources/bpf-next/drivers/vdpa/ifcvf/Makefile

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/ifcvf/Makefile`
Build rule for Intel IFCVF: emits `ifcvf.o` from `ifcvf_main.o` and `ifcvf_base.o`. The split hints at a low-level hardware/capability layer plus a higher-level vDPA management/device layer.
