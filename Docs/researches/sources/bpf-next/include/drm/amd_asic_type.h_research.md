# Research: sources/bpf-next/include/drm/amd_asic_type.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/amd_asic_type.h`
AMD GPU ASIC enumeration header with stable `enum amd_asic_type`, exported name table, and device/revision quirk mapping struct. Integration role is common cross-driver identification and quirk dispatch. Study note: numeric ordering is part of the implicit ABI for in-tree users, so insertions are likely sensitive.
