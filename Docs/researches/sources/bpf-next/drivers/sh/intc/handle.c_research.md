# Research: sources/bpf-next/drivers/sh/intc/handle.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/handle.c`
- Purpose: translates descriptor metadata into encoded mask/priority/sense/ack “handles” and provides bulk enable/disable helpers for enum IDs and groups.
- Key symbols/config: `intc_get_mask_handle()`, `intc_get_prio_handle()`, `intc_get_sense_handle()`, `intc_set_ack_handle()`, `intc_get_ack_handle()`, `intc_enable_disable_enum()`.
- Dependencies/integration: sits between static controller descriptors and runtime register access; uses group metadata to fall back from per-source to grouped control.
- Risks: correctness depends on descriptor tables being internally consistent; many helper paths recurse through group IDs and silently return 0 when no mapping exists.
- Study notes: this file explains where the encoded handles used everywhere else actually come from.
