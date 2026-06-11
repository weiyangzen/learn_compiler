# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.c

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.c`
- Purpose: core EF100 hardware backend. It implements MCDI transport, firmware capability parsing, design-parameter validation, event queue processing, stats, filter-table setup, reset policy, PHY probe, MAE/representor bootstrap, and the PF/VF `efx_nic_type` tables.
- Important symbols/configuration: `ef100_mcdi_*` functions define the EF100 MCDI mailbox transport; `efx_ef100_init_datapath_caps()` reads capability flags1/2/3 and enables TSOv3-related netdev features; `ef100_check_design_params()` parses the TLV parameter block exposed in MMIO and rejects incompatible hardware settings; `ef100_ev_process()` is phase-bit-driven unlike EF10’s “event present” model; `ef100_probe_main()` initializes defaults, checks firmware version (`>= 1.1.0.1000`), privilege mask, and unsupported unsolicited-event credits; `ef100_pf_nic_type`/`ef100_vf_nic_type` define the hardware contract.
- Dependencies: MMIO layout from `ef100_regs.h`, MCDI command helpers, common queue code, EF100 RX/TX helpers, MAE/TC/representor code, PHY helpers, and Linux reset/netdev APIs.
- Integration role: this is the central hardware abstraction below `ef100_netdev.c` and above low-level RX/TX helpers; it exposes all EF100-specific policy to the generic `efx` framework through `struct efx_nic_type`.
- Risks: design-parameter parsing is compatibility-critical and can fail probe on unknown required behavior; stats are refreshed through temporary atomic allocations; reset semantics are intentionally narrow (`RESET_TYPE_ALL` or disable), so management reset requests may leave the device closed; empty `ef100_mcdi_reboot_detected()` means reboot recovery is lighter than EF10’s and depends on higher layers reopening cleanly.
- Study notes: the TLV design-parameter parser is the most novel part; pair it with `ef100_regs.h` enum constants. Also note the deliberate firmware gate on old event descriptor formats and unsupported unsolicited-event credits.
