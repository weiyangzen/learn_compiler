# Research: sources/bpf-next/drivers/virt/coco/guest/tsm-mr.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/guest/tsm-mr.c`
- Purpose: generic sysfs binary-attribute generator for TSM measurement registers with cached refresh and optional writable “extend” support.
- Important symbols: `struct tm_context`, `tm_digest_read()`, `tm_digest_write()`, `tsm_mr_create_attribute_group()`, `tsm_mr_free_attribute_group()`, MR flags such as `TSM_MR_F_LIVE`, `TSM_MR_F_WRITABLE`, `TSM_MR_F_NOHASH`.
- Dependencies/integration: consumes `struct tsm_measurements` and `struct tsm_measurement_register`; emits an attribute group typically attached to a device or miscdevice; traces via `trace/events/tsm_mr.h`.
- Risks: refresh staleness is tracked globally per context, not per MR; correctness assumes most architectures can refresh all MRs in one shot. Attribute names are synthesized and deduplicated manually.
- Study notes: the API contract is strict: live MRs need `refresh`, writable MRs need `write`, and hash-bearing names are exposed as `name:hashalgo`.
