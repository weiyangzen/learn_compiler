# Research: sources/bpf-next/drivers/scsi/libsas/sas_host_smp.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_host_smp.c`
- Purpose: implements an SMP responder for SAS hosts themselves when `CONFIG_SCSI_SAS_HOST_SMP` is enabled.
- Important symbols:
  - Discovery/reporting responders: `sas_host_smp_discover()`, `sas_report_phy_sata()`.
  - GPIO support: `to_sas_gpio_gp_bit()`, exported test helper `try_test_sas_gpio_gp_bit()`, `sas_host_smp_write_gpio()`.
  - PHY control: `sas_phy_control()`.
  - BSG entry point: `sas_smp_host_handler()`, which parses SMP requests and constructs responses for host-originated virtual SMP services.
- Dependencies/integration:
  - Uses LLD optional hooks like `lldd_write_gpio` and `lldd_control_phy`.
  - Reuses libsas ATA reset mediation via `sas_try_ata_reset()` for `PHY_FUNC_LINK_RESET`.
  - Backs the “no rphy” path in `sas_smp_handler()` from `sas_expander.c`.
- Risks:
  - Response building is manual byte-level framing; unsupported or undersized requests are easy to mishandle.
  - Some SMP functions are stubbed/unimplemented, so callers must tolerate `SMP_RESP_FUNC_UNK`.
- Study notes:
  - This is not expander control; it emulates a minimal SMP target for the host/controller side.
  - The GPIO bit-layout helper encodes SFF-8485 framing quirks and is worth isolating if debugging enclosure LEDs or GPIO semantics.
