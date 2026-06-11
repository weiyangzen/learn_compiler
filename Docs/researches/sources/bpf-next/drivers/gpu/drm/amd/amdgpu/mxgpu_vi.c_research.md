# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c`
- Purpose: VI-generation virtualization support. It has two major responsibilities: programming chip-specific “golden” register sequences for Fiji/Tonga, and implementing the older VI mailbox protocol plus FLR IRQ handling via `xgpu_vi_virt_ops`.
- Important symbols: the large `xgpu_*_golden_*` arrays are register/mask/value triplets consumed by `amdgpu_device_program_register_sequence()`; `xgpu_vi_mailbox_send_ack()`, `xgpu_vi_poll_ack()`, and `xgpu_vi_poll_msg()` implement the simpler VI handshake; `xgpu_vi_mailbox_flr_work()` schedules host-FLR recovery; `xgpu_vi_virt_ops` exports request/release/reset/wait operations but leaves `.trans_msg = NULL`.
- Dependencies/configuration: depends on many VI-era register definition headers, `REG_SET_FIELD`/`REG_FIELD_MASK` field packing, the IRQ framework, and reset-domain recovery helpers. Mailbox IRQ IDs are legacy client `135`/`138`.
- Integration role: this is the VI-specific virtualization backend and early hardware programming hook. `xgpu_vi_init_golden_registers()` applies board-family tuning before runtime virtualization uses the mailbox channel.
- Risks: the mailbox path is mostly single-DWORD and less featureful than NV; it contains a visible workaround for hosts that do not assert VALID on `IDH_FLR_NOTIFICATION_CMPL`; `BUG_ON("Doesn't support chip type.\n")` in the default ASIC case deliberately crashes on unsupported hardware; the code is polling-heavy and logs generic “ack from pf” errors even on message wait failures.
- Study notes: VI only waits for `IDH_READY_TO_ACCESS_GPU` on init/fini/reset access requests, and hypervisor-triggered FLR IRQ handling is suppressed when `amdgpu_gpu_recovery` is enabled. There is no visible init-data, RAS, or bad-page mailbox protocol here.
