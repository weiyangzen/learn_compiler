# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_ipi_msg.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_ipi_msg.h`
- Purpose: wire-format definitions for AP<->VPU decoder IPC messages.
- Important symbols/configuration: `enum vdec_ipi_msgid`, generic command/ack headers, init/start/get-param message structs, and ABI-version-aware `inst_id` vs `vpu_inst_addr` fields.
- Dependencies: fixed-width integer types and `enum vdec_get_param_type` semantics.
- Integration role: consumed by `vdec_vpu_if.c` when building/scraping firmware messages.
- Risks: pure ABI header; layout/field changes must stay synchronized with firmware. `codec_type` and `param_type` values are part of the protocol.
- Study notes: ABI v2 switches from raw firmware instance addresses to `inst_id`, which explains branches in decoder VPU helpers.
