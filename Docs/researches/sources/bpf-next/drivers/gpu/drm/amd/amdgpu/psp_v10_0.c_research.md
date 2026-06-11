# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`
Purpose: PSP v10 backend that populates `psp_context->funcs` with microcode and ring-management routines for this IP generation.

Important symbols/configuration: `psp_v10_0_init_microcode()` loads ASD and TA firmware via the generic helpers and contains a device-specific secure-display disable quirk for GC `9.1.0`, PCI revision `0xa1`, and firmware version threshold `0x27000008`. Ring creation/destruction uses `mmMP0_SMN_C2PMSG_{64,67,69,70,71}` and waits on `MBOX_TOS_RESP_FLAG`.

Dependencies/integration: depends on generic PSP services from `amdgpu_psp.h` (`psp_init_*_microcode`, `psp_wait_for`) plus SOC15 register accessors. It plugs into higher-level PSP orchestration entirely through `struct psp_funcs`.

Risks/study notes: `ring_type` is ignored by `psp_v10_0_ring_stop()` and destroy always tears down `km_ring`, so multi-ring evolution would need care. The mode1 reset hook is a stub returning `-EINVAL`, so callers must tolerate unsupported reset on this generation.
