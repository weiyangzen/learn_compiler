# Research: sources/bpf-next/drivers/tee/qcomtee/primordial_obj.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/primordial_obj.c`
- Purpose/integration: Defines the static privileged callback object exposed to QTEE for kernel-native services: map region, yield, and sleep.
- Key symbols/risks/study notes: `qcomtee_primordial_obj_dispatch()` validates op-specific argument layouts, calls `qcomtee_mem_object_map()` for mapping, and arranges cleanup via `oic->data`; `qcomtee_primordial_obj_notify()` drops the returned mapping object if callback submission failed. This is a privileged escape hatch, so argument validation here is security-sensitive.
