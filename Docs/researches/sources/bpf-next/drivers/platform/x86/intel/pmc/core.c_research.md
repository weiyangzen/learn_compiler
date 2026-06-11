# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/core.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/core.c`
Purpose: Main Intel PMC core driver. It probes the platform PMC device, maps register spaces, integrates SSRAM/PMT telemetry, exposes debugfs/sysfs views, manages suspend/resume accounting, and dispatches to platform-specific regmaps/hooks.

Important symbols/configuration:
- Low-level MMIO helpers: `pmc_core_reg_read()`, `pmc_core_reg_write()`, `pmc_core_reg_read_byte()`.
- Sysfs: `etr3` attribute with lock-aware visibility; writes only permit `ETR3_CF9GR`.
- Debugfs producers: residency, PFEAR, LTR, MPHY/PLL, SLP_S0 debug, substate status/live status/residencies/requirements, PSON residency, die C6.
- Telemetry ingestion: `pmc_core_pmt_get_lpm_req()`, `pmc_core_pmt_get_blk_sub_req()`, `pmc_core_get_telem_info()`, `pmc_core_punit_pmt_init()`.
- Init path: `generic_core_init()` chooses SSRAM multi-PMC discovery or legacy single-PMC mapping.
- PM hooks: `pmc_core_suspend()`, `pmc_core_resume()`, `pmc_core_resume_common()`.

Dependencies:
- Central consumer of `struct pmc_reg_map` from platform files.
- Depends on PMT telemetry (`../pmt/telemetry.h`, `ssram_telemetry.h`) and SSRAM helper driver.
- Uses x86 CPU matching, ACPI, DMI, debugfs, sysfs, PCI, and MSR/TSC infrastructure.

Integration role:
- Owns the platform driver `intel_pmc_core`.
- Matches CPU families to `pmc_dev_info` in `intel_pmc_core_ids[]`.
- Bridges declarative platform maps into runtime observability and suspend diagnostics.

Risks:
- `pmc_core_resume_common()` captures `maps` and `offset` from the primary PMC once, then iterates all PMCs; if secondary PMCs need different `lpm_sts` arrays or offsets, the display path may be wrong.
- `pmc_for_each_mode` skips mode `0` because the macro assigns then tests `__cond && ((mode)=...)`; any enabled `S0i2.0`/mode-zero state is silently omitted throughout mode iteration.
- Telemetry failure in SSRAM mode aborts init after MMIO mapping, so PMT endpoint availability is effectively part of platform bring-up for newer platforms.
- `device_initialized` prevents multiple instances globally, which is intentional but makes hotplug/test environments non-reentrant.

Study notes:
- The driver has two data planes: direct PWRM MMIO reads and PMT telemetry reads.
- Most platform files only populate `pmc_reg_map`; understanding `core.c` explains how those tables become user-visible diagnostics.
