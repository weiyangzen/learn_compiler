# Research: sources/bpf-next/drivers/firmware/xilinx/zynqmp-crypto.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-crypto.c`
- Purpose: exported wrapper layer for firmware-backed crypto/security services on ZynqMP/Versal platforms.
- Important symbols: `zynqmp_pm_aes_engine()` and `zynqmp_pm_sha_hash()` forward to `zynqmp_pm_invoke_fn()`. `xlnx_get_crypto_dev_data()` selects per-family feature data after checking family info and feature availability. The `versal_pm_aes_*` functions are thin wrappers for AES key programming and AES-GCM operation stages.
- Dependencies/integration: entirely dependent on the platform management firmware API in `linux/firmware/xlnx-zynqmp.h`; all 64-bit addresses are split into upper/lower 32-bit arguments before the SMC/firmware call path.
- Risks/study notes: validation is minimal by design; callers must provide valid firmware-visible buffers and interpret firmware status codes. `xlnx_get_crypto_dev_data()` expects a sentinel-terminated feature table (`feature->family == 0`) and returns `ERR_PTR()` on either family lookup or feature-gate failure.
