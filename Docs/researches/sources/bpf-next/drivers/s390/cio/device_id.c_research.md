# Research: sources/bpf-next/drivers/s390/cio/device_id.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/device_id.c`
- Purpose: builds and runs SENSE ID recognition I/O and falls back to `diag210` on z/VM when direct recognition fails.
- Important symbols: `diag210_to_senseid`, `diag210_get_dev_info`, `snsid_init`, `snsid_check`, `snsid_callback`, `ccw_device_sense_id_start`; key constants are `SENSE_ID_RETRIES`, `SENSE_ID_TIMEOUT`, `SENSE_ID_MIN_LEN`, `SENSE_ID_BASIC_LEN`.
- Dependencies: uses `ccw_request` from `io_sch.h`, `senseid` DMA storage in `ccw_device_dma_area`, VM detection via `machine_is_vm()`, and completion callback into `ccw_device_sense_id_done()` in the FSM.
- Integration role: provides the recognition request implementation behind `DEV_STATE_SENSE_ID` and `DEV_STATE_DISCONNECTED_SENSE_ID`.
- Risks: the `diag210_to_senseid()` device-class mapping table is static and incomplete by construction; unknown VM tuples become `-ENODEV`. `snsid_check()` restarts on short/incomplete data, so request retry behavior matters for flaky hardware.
- Study notes: the request object is assembled manually: one `CCW_CMD_SENSE_ID`, path mask from `pam & opm`, a validation callback, then `ccw_request_start()`.
