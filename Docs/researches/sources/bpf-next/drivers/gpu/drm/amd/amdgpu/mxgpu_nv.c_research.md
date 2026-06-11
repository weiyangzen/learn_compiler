# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- Purpose: Navi-era SR-IOV VF/PF mailbox implementation for AMDGPU virtualization. It handles GPU access arbitration, init-data exchange, reset/FLR coordination, RAS signaling, and mailbox IRQ/workqueue plumbing, then exposes all of that through `xgpu_nv_virt_ops`.
- Important symbols: `xgpu_nv_send_access_requests_with_param()` is the central request/response path; `xgpu_nv_mailbox_trans_msg()` writes four DWORD payloads then waits for PF ACK; `xgpu_nv_poll_msg()` maps `IDH_UNRECOV_ERR_NOTIFICATION` to `ras->is_rma`; `xgpu_nv_mailbox_rcv_irq()` dispatches async mailbox events into reset or bad-page work; `xgpu_nv_request_init_data()` negotiates `GPU_CRIT_REGION_V2` and fills `adev->virt.init_data_header`.
- Dependencies/configuration: relies on mailbox register macros from `mxgpu_nv.h`, raw register helpers like `RREG32_NO_KIQ`/`WREG32_NO_KIQ`, AMDGPU IRQ registration (`amdgpu_irq_add_id/get/put`), reset-domain scheduling, `amdgpu_ras_get_context()`, and virtualization state in `adev->virt`. IRQ source IDs are hard-coded as BIF client `135` (receive) and `138` (ack).
- Integration role: this is the NV-specific backend for `struct amdgpu_virt_ops`; higher-level virtualization code can request full GPU ownership, reset access, init data, bad pages, CPER dumps, remote RAS commands, and FLR readiness without knowing mailbox details.
- Risks: handshake correctness depends on strict hardware ordering and on clearing `TRN_MSG_VALID` before polling ACK; much of the path is sleep/poll based and can stall for seconds; unsupported/older hosts are special-cased only for `IDH_REQ_GPU_INIT_DATA`; several behaviors hinge on magic mailbox event values and mailbox register semantics not enforced by types.
- Study notes: the file mixes synchronous polling paths with async IRQ/workqueue recovery. `IDH_REQ_GPU_INIT_ACCESS` and `IDH_REQ_GPU_RESET_ACCESS` additionally capture a checksum key from `RCV_DW2`, and unrecoverable PF notifications permanently halt runtime services by setting RMA state.
