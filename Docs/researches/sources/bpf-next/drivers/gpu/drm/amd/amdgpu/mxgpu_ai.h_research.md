# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.h`
Purpose: public protocol/header for the AI mailbox virtualization path. Important symbols: timeout/retry constants, `enum idh_request`, `enum idh_event`, exported `xgpu_ai_virt_ops`, IRQ setup helpers, and byte-offset macros `AI_MAIBOX_CONTROL_TRN_OFFSET_BYTE` / `AI_MAIBOX_CONTROL_RCV_OFFSET_BYTE`. Dependencies: NBIO mailbox register symbol `mmBIF_BX_PF0_MAILBOX_CONTROL` and `SOC15_REG_OFFSET`. Integration role: shared protocol contract between the mailbox implementation and other virtualization code. Risks/study notes: request/event enums are ABI-like values shared with firmware/host; renumbering would be breaking. The offset macros operate at byte granularity over a register-space address, which is easy to misuse if callers assume normal dword offsets.
