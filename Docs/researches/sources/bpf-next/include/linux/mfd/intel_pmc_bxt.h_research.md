# Research: sources/bpf-next/include/linux/mfd/intel_pmc_bxt.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/intel_pmc_bxt.h`
Purpose: shared state and helper prototypes for the Intel Broxton PMC, mainly around GCR access and S0ix telemetry. Important symbols: GCR register offsets, `PMC_CFG_NO_REBOOT_EN` bit, `struct intel_pmc_dev` with SCU IPC link, mapped GCR base, spinlock, and telemetry resource, plus `intel_pmc_gcr_read64()`, `intel_pmc_gcr_update()`, and `intel_pmc_s0ix_counter_read()` with build-time stubs. Dependencies/integration: child PMC consumers need SCU IPC and MMIO access coordinated through this parent. Risks/study notes: APIs are conditionally compiled; non-enabled builds return `-ENOTSUPP`, unlike other PMIC headers that often return success. Callers should treat telemetry/GCR access as optional platform capability.
