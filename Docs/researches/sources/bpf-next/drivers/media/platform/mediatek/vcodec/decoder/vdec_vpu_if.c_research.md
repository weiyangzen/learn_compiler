# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.c`
- Purpose: decoder-side firmware transport wrapper for init/start/core/end/reset/get-param IPC.
- Important symbols/configuration: `handle_init_ack_msg()`, `handle_get_param_msg_ack()`, `vpu_dec_ipi_handler()`, `vcodec_vpu_send_msg()`, and helpers `vpu_dec_*()`. It tracks firmware ABI version and chooses `inst_id` vs instance address.
- Dependencies: decoder IPC message structs, firmware IPI registration/send functions, decoder device context list for validating returned AP instance pointers.
- Integration role: codec decoders call these helpers instead of dealing with raw IPC. It maps returned VPU-side VSI memory into AP virtual space.
- Risks: invalid or stale `ap_inst_addr` is treated as a protocol failure; the check against `ctx_list` is a safety guard. Unsupported firmware ABI versions set `failure` and abort later operations.
- Study notes: this code assumes synchronous request/ack semantics via `mtk_vcodec_fw_ipi_send()` plus shared `failure/signaled` state rather than explicit waits in this file.
