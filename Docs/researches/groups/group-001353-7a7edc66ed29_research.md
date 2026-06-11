## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- Purpose: Navi-era SR-IOV VF/PF mailbox implementation for AMDGPU virtualization. It handles GPU access arbitration, init-data exchange, reset/FLR coordination, RAS signaling, and mailbox IRQ/workqueue plumbing, then exposes all of that through `xgpu_nv_virt_ops`.
- Important symbols: `xgpu_nv_send_access_requests_with_param()` is the central request/response path; `xgpu_nv_mailbox_trans_msg()` writes four DWORD payloads then waits for PF ACK; `xgpu_nv_poll_msg()` maps `IDH_UNRECOV_ERR_NOTIFICATION` to `ras->is_rma`; `xgpu_nv_mailbox_rcv_irq()` dispatches async mailbox events into reset or bad-page work; `xgpu_nv_request_init_data()` negotiates `GPU_CRIT_REGION_V2` and fills `adev->virt.init_data_header`.
- Dependencies/configuration: relies on mailbox register macros from `mxgpu_nv.h`, raw register helpers like `RREG32_NO_KIQ`/`WREG32_NO_KIQ`, AMDGPU IRQ registration (`amdgpu_irq_add_id/get/put`), reset-domain scheduling, `amdgpu_ras_get_context()`, and virtualization state in `adev->virt`. IRQ source IDs are hard-coded as BIF client `135` (receive) and `138` (ack).
- Integration role: this is the NV-specific backend for `struct amdgpu_virt_ops`; higher-level virtualization code can request full GPU ownership, reset access, init data, bad pages, CPER dumps, remote RAS commands, and FLR readiness without knowing mailbox details.
- Risks: handshake correctness depends on strict hardware ordering and on clearing `TRN_MSG_VALID` before polling ACK; much of the path is sleep/poll based and can stall for seconds; unsupported/older hosts are special-cased only for `IDH_REQ_GPU_INIT_DATA`; several behaviors hinge on magic mailbox event values and mailbox register semantics not enforced by types.
- Study notes: the file mixes synchronous polling paths with async IRQ/workqueue recovery. `IDH_REQ_GPU_INIT_ACCESS` and `IDH_REQ_GPU_RESET_ACCESS` additionally capture a checksum key from `RCV_DW2`, and unrecoverable PF notifications permanently halt runtime services by setting RMA state.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.h`
- Purpose: protocol and register definition header for the NV mailbox path.
- Important symbols/configuration: timeout/retry constants (`NV_MAILBOX_POLL_ACK_TIMEDOUT`, `NV_MAILBOX_POLL_MSG_TIMEDOUT`, `NV_MAILBOX_POLL_FLR_TIMEDOUT`, `NV_MAILBOX_POLL_MSG_REP_MAX`); richer `enum idh_request`/`enum idh_event` sets than VI, including RAS, CPER dump, bad-page, and remote-command messages; register offsets for mailbox control, TX/RX payload DWORDs, and interrupt control.
- Dependencies: consumed by `mxgpu_nv.c`; assumes `struct amdgpu_device` and `struct amdgpu_virt_ops` are already available from AMDGPU headers.
- Integration role: this is effectively the VF/PF mailbox ABI for Navi virtualization. The numeric enum values and register offsets are part of the contract shared with the host/hypervisor path.
- Risks: protocol values are hard-coded ABI numbers, so changes are compatibility-sensitive; the control-byte macros (`NV_MAIBOX_*`) are byte-oriented and easy to misuse; this header defines generic enum names (`IDH_*`) that would collide with the VI header if both were included in one translation unit.
- Study notes: compared with `mxgpu_vi.h`, NV extends the protocol from basic access/reset signaling into a broader service channel for runtime error handling and init-data negotiation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c`
- Purpose: VI-generation virtualization support. It has two major responsibilities: programming chip-specific “golden” register sequences for Fiji/Tonga, and implementing the older VI mailbox protocol plus FLR IRQ handling via `xgpu_vi_virt_ops`.
- Important symbols: the large `xgpu_*_golden_*` arrays are register/mask/value triplets consumed by `amdgpu_device_program_register_sequence()`; `xgpu_vi_mailbox_send_ack()`, `xgpu_vi_poll_ack()`, and `xgpu_vi_poll_msg()` implement the simpler VI handshake; `xgpu_vi_mailbox_flr_work()` schedules host-FLR recovery; `xgpu_vi_virt_ops` exports request/release/reset/wait operations but leaves `.trans_msg = NULL`.
- Dependencies/configuration: depends on many VI-era register definition headers, `REG_SET_FIELD`/`REG_FIELD_MASK` field packing, the IRQ framework, and reset-domain recovery helpers. Mailbox IRQ IDs are legacy client `135`/`138`.
- Integration role: this is the VI-specific virtualization backend and early hardware programming hook. `xgpu_vi_init_golden_registers()` applies board-family tuning before runtime virtualization uses the mailbox channel.
- Risks: the mailbox path is mostly single-DWORD and less featureful than NV; it contains a visible workaround for hosts that do not assert VALID on `IDH_FLR_NOTIFICATION_CMPL`; `BUG_ON("Doesn't support chip type.\n")` in the default ASIC case deliberately crashes on unsupported hardware; the code is polling-heavy and logs generic “ack from pf” errors even on message wait failures.
- Study notes: VI only waits for `IDH_READY_TO_ACCESS_GPU` on init/fini/reset access requests, and hypervisor-triggered FLR IRQ handling is suppressed when `amdgpu_gpu_recovery` is enabled. There is no visible init-data, RAS, or bad-page mailbox protocol here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.h`
- Purpose: minimal protocol/header surface for VI virtualization.
- Important symbols/configuration: `VI_MAILBOX_TIMEDOUT`, `VI_MAILBOX_RESET_TIME`, a small `enum idh_request` containing only access/reset/log-error messages, and a small `enum idh_event` containing only clear/access-ready/FLR events.
- Dependencies: consumed by `mxgpu_vi.c`; declares the exported `xgpu_vi_virt_ops` and mailbox/golden-register setup functions.
- Integration role: defines the ABI shape expected by the VI mailbox code and higher-level AMDGPU virtualization glue.
- Risks: like the NV header, it uses generic `IDH_*` enum constants that would clash if co-included with another mailbox header; the sparse protocol surface means feature expansion happens elsewhere rather than through this interface.
- Study notes: this header makes the VI/NV split explicit: same conceptual mailbox flow, but very different capability sets and timeout policies.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.c`
- Purpose: full Interrupt Handler (IH) IP block implementation for Navi10-class hardware. It initializes ring register offsets, allocates and enables IH rings, manages ring read/write pointers, handles overflow/rearm cases, exposes self-IRQ processing, and plugs into the AMDGPU IP-block lifecycle.
- Important symbols: `navi10_ih_init_register_offset()` maps ring register addresses into `adev->irq.{ih,ih1,ih2}.ih_regs`; `force_update_wptr_for_self_int()` programs self-interrupt write-pointer flush behavior for newer OSSSYS revisions; `navi10_ih_enable_ring()` and `navi10_ih_toggle_ring_interrupts()` perform hardware ring bring-up/teardown; `navi10_ih_get_wptr()` handles overflow detection and recovery; `navi10_ih_set_rptr()` writes rptr through doorbells or MMIO; `navi10_ih_ip_block` and `navi10_ih_funcs` register the implementation with core AMDGPU.
- Dependencies/configuration: depends on AMDGPU IH infrastructure, OSSSYS register headers, PSP indirect register programming for SR-IOV VFs, NBIO callbacks (`ih_control`, `ih_doorbell_range`), PCI bus mastering, and workqueues for ring1/ring2 self-interrupt processing. `sw_init` chooses bus vs GPU virtual addresses based on APU status and firmware load type.
- Integration role: this is the Navi10 `AMD_IP_BLOCK_TYPE_IH` backend. It is the low-level interrupt transport used by the wider driver, including virtualization-specific cases where register programming must go through PSP.
- Risks: `ih1` and `ih2` are explicitly initialized with `ring_size = 0` here, so ring1/ring2 logic exists but is dormant unless configured elsewhere; overflow handling intentionally skips ahead by 32 entries, which recovers progress at the cost of potentially dropped IVs; `is_idle`, `wait_for_idle`, and `soft_reset` are stubs/TODOs; rearm logic is heuristic and capped by `MAX_REARM_RETRY`.
- Study notes: ring0 is special in several places: it alone gets `ENABLE_INTR`, writeback address programming, and normal WPTR writeback use. For some IP revisions, GPA enable is programmed through `mmIH_CHICKEN_Sienna_Cichlid` rather than the default `mmIH_CHICKEN`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.h`
- Purpose: public declaration header for the Navi10 IH IP block.
- Important symbols: `extern const struct amdgpu_ip_block_version navi10_ih_ip_block;`.
- Dependencies: consumed by code that assembles AMDGPU IP blocks; assumes AMDGPU core type definitions are already in scope.
- Integration role: this is the entry point that lets the wider driver register/select the Navi10 IH implementation.
- Risks: minimal in isolation; the header exposes only the block symbol, so all behavioral details live in the C file.
- Study notes: useful as a boundary marker when tracing how ASIC-specific IH implementations are wired into the AMDGPU IP-block table.
