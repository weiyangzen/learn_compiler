# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.c`
Purpose: Auxiliary PCI driver that discovers PMC SSRAM headers, extracts PMC device IDs and PWRM base addresses, and registers PMT telemetry capability entries through Intel VSEC.

Important symbols/configuration:
- SSRAM header offsets: `SSRAM_PWRM_OFFSET`, `SSRAM_DVSEC_OFFSET`, `SSRAM_PCH_OFFSET`, `SSRAM_IOE_OFFSET`, `SSRAM_DEVID_OFFSET`.
- `pmc_ssram_telemetry_get_pmc()`: reads main or secondary PMC SSRAM headers, stores `devid` and `base_addr`, and registers PMT DVSEC telemetry.
- `pmc_ssram_telemetry_get_pmc_info()`: exported accessor used by `core.c`; returns `-EAGAIN` until probe completion.
- `device_probed` with `smp_wmb()/smp_rmb()`: lockless publication of discovered PMC metadata.

Dependencies:
- Uses PCI BAR access, `intel_vsec_register()`, and the shared `pmc_ssram_telemetry` struct from the local header.
- Consumed directly by `generic_core_init()` via `pmc_core_pmc_add()`.

Integration role:
- Essential for newer SSRAM-backed multi-PMC platforms; it provides both address discovery and PMT capability registration.
- Probe matches on main PMC PCI IDs for MTL/ARL/LNL/PTL/WCL.

Risks:
- Global static state (`pmc_ssram_telems`, `device_probed`) assumes one relevant SSRAM provider system-wide.
- Secondary PMC BAR addresses are trusted if nonzero; no additional validation is done beyond successful mapping.

Study notes:
- This is the discovery half of newer PMC support; `core.c` is the consumer half.
- `pmc_ssram_telemetry_add_pmt()` effectively synthesizes VSEC telemetry entries from SSRAM metadata rather than standard PCI discovery alone.
