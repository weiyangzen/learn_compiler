# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.c`
- Purpose: uploads GuC firmware: programs pre-load shim registers, transfers RSA signature, DMA-loads microcode, polls boot status, and converts firmware/bootrom state into kernel error reporting.
- Important symbols/config: `guc_prepare_xfer()`, `guc_xfer_rsa*()`, `guc_load_done()`, `guc_wait_ucode()`, `intel_guc_fw_upload()`, and build-dependent `GUC_LOAD_RETRY_LIMIT`.
- Dependencies/integration: depends on `intel_uc_fw`, uncore MMIO register definitions, RPS frequency reads, and `intel_guc_print` for detailed failure telemetry; transitions firmware status to `RUNNING` or `LOAD_FAIL`.
- Risks/study notes: sequencing is hardware-sensitive and platform-version gated; timeout logic is intentionally generous because GT frequency can stall progress; status decoding is a key place to study when boot failures differ across IP versions.
