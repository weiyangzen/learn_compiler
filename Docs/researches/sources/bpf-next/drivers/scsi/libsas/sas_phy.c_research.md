# Research: sources/bpf-next/drivers/scsi/libsas/sas_phy.c

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_phy.c`
Purpose: SAS PHY registration and PHY-event handling.

Important symbols/configuration:
- PHY event workers:
  - `sas_phye_loss_of_signal()`: clears `phy->error`, deforms port.
  - `sas_phye_oob_done()`: only clears error count.
  - `sas_phye_oob_error()`: deforms port; if no port exists and PHY is enabled, escalates from hard resets on first two failures to disabling PHY on third.
  - `sas_phye_spinup_hold()`: asks LLDD to release spinup hold.
  - `sas_phye_resume_timeout()`: if PHY is still suspended, clears suspend state and deforms port.
  - `sas_phye_shutdown()`: disables a bursty PHY via LLDD and resets `in_shutdown`.
- `sas_register_phys()` / `sas_unregister_phys()`: allocate/add/remove transport `sas_phy` objects for each `asd_sas_phy`, initialize locks/list linkage, and seed transport-visible identify/linkrate fields as unknown.
- `sas_phy_event_fns[PHY_NUM_EVENTS]`: indexed dispatch table from PHY event enum to worker function.

Dependencies:
- Transport APIs `sas_phy_alloc()`, `sas_phy_add()`, `sas_phy_delete()`, `sas_phy_free()`.
- LLDD callback `lldd_control_phy()`.
- Port-side teardown via `sas_deform_port()`.

Integration role:
- Converts low-level PHY state changes into transport-visible object lifecycle and libsas recovery actions. `sas_init.c` and LLDDs queue events; this file defines what each event means.

Risks:
- OOB error escalation is stateful on `phy->error`; repeated transient failures can disable a PHY entirely.
- `sas_phye_shutdown()` assumes LLDD disable support and logs rather than recovering if disable fails.
- Rollback in `sas_register_phys()` is correct for already-added PHYs only; partially initialized current PHY is explicitly freed before rollback.

Study notes:
- The `sas_phy_event_fns` table is central ABI-like glue: event enum ordering must stay aligned with producers elsewhere.
- Compare `PHYE_RESUME_TIMEOUT` handling here with `_sas_resume_ha()` in `sas_init.c`.
