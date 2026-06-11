# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_rpc.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_rpc.c`
- Purpose: generic RPC façade that selects encoder/decoder backend ops, implements command/message ring-buffer I/O, and exposes backend lookup helpers for cores and instances.
- Important symbols/config: `vpu_rpc_send_cmd_buf()` and `vpu_rpc_receive_msg_buf()` implement shared-memory ring encoding; `imx8q_rpc_ops[]` binds encoder to Windsor and decoder to Malone; `vpu_core_get_iface()`/`vpu_inst_get_iface()` choose backend by platform and core type.
- Dependencies/integration: central bridge between generic command/message/core code and backend-specific firmware layouts/protocols.
- Risks/study notes: ring format packs index/num/id into one word with fixed bit widths; backend table indexes by `enum vpu_core_type`, so the non-dense `VPU_CORE_TYPE_DEC = 0x10` relies on the array being explicitly indexed, not sequentially iterated.
