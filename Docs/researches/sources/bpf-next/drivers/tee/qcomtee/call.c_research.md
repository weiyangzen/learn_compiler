# Research: sources/bpf-next/drivers/tee/qcomtee/call.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/call.c`
- Purpose/integration: TEE-core-facing call layer for QCOMTEE; validates object-invoke parameters, translates `tee_param` <-> internal `qcomtee_arg`, manages per-context QTEE object IDs, and implements supplicant request ingress/egress.
- Key symbols/risks/study notes: `qcomtee_object_invoke()` is the main entry, with helpers for context object tables, OBJREF conversions, parameter shape checks, and root-object restrictions; `qcomtee_supp_recv/send()` are the QTEE-side supplicant API. Important risks are object lifetime across async release, correct double-get/double-put rules for callback objects, and strict limits of 64 total args / 16 per type.
