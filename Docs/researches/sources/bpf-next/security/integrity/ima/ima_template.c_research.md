# Research: sources/bpf-next/security/integrity/ima/ima_template.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_template.c`
- Manages template descriptors, builtin/custom template registration, template field lookup, initialization, and kexec measurement-list restoration parsing.
- Builtin templates include `ima`, `ima-ng`, `ima-sig`, `ima-buf`, `ima-modsig`, `evm-sig`, and a placeholder custom-format slot. `supported_fields[]` maps field IDs to field init/show handlers from `ima_template_lib`.
- Key APIs are `lookup_template_desc()`, `template_desc_init_fields()`, `ima_template_desc_current()`, `ima_template_desc_buf()`, `ima_template_has_modsig()`, `ima_init_template()`, and `ima_restore_measurement_list()`.
- Integration role: templates control both what gets hashed into PCRs and what userspace sees in ascii/binary measurement exports; buffer measurements default to the `ima-buf` template.
- Risks/study notes: the legacy `ima` template is special-cased and not restorable from kexec data; restoring unknown templates can dynamically register descriptor formats, but only after validating field IDs; template correctness directly affects modsig and fs-verity observability.
