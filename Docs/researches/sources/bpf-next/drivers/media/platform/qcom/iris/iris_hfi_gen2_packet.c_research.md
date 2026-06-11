# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.c`
- Purpose: low-level gen2 packet constructor plus V4L2-to-HFI colorspace/metadata packing helpers.
- Important symbols/config: `iris_hfi_gen2_create_header()` / `create_packet()`, system packet builders (`sys_init`, image version, IFPC, PC prep), and `iris_hfi_gen2_get_color_info()` bit-packing layout.
- Dependencies/integration: consumes `core->header_id` / `packet_id`, platform UBWC config, and the reusable `packet` buffer in `struct iris_inst_hfi_gen2`.
- Risks/study notes: packet builder mutates header size and packet count incrementally, so callers must allocate enough backing space; bit-packing helpers are mirrored by decode-side unpacking in gen2 response code.
