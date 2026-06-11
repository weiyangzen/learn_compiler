# Research: sources/bpf-next/drivers/scsi/device_handler/scsi_dh_hp_sw.c

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_hp_sw.c`
- Purpose: minimal handler for older HP/Compaq MSA active/passive arrays where passive paths return `NOT READY 04/02` and are activated with `START STOP UNIT`.
- Core state: `hp_sw_dh_data` tracks `path_state`, retry limits, and bound `sdev`.
- Main logic: `hp_sw_tur()` sends TEST UNIT READY and classifies path as active or passive via `tur_done()`; `hp_sw_activate()` reruns TUR and, if passive, sends `hp_sw_start_stop()`.
- Request gating: `hp_sw_prep_fn()` rejects I/O on non-active paths.
- Error/retry behavior: `hp_sw_start_stop()` treats `NOT READY 04/03` as a retryable switch-over-in-progress condition; TUR allows unlimited retries for `UNIT ATTENTION` using `scsi_failures`.
- Integration role: registers handler `"hp_sw"` with attach/detach/activate/prep hooks.
- Dependencies: SCSI DH framework and specific sense-code semantics from this storage family.
- Risks: extremely device-specific and intentionally simplistic; it does not maintain asynchronous background state, so correctness depends on synchronous command outcomes and the array’s sense behavior.
- Study notes: easiest file in the set; read as a compact example of a SCSI device handler.
