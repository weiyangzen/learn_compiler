# Research: sources/bpf-next/drivers/s390/cio/device_status.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/device_status.c`
- Purpose: accumulates IRB/SCSW/ESW/ECW status across interrupts and issues basic SENSE when required.
- Important symbols: `ccw_device_accumulate_irb`, `ccw_device_do_sense`, `ccw_device_accumulate_basic_sense`, `ccw_device_accumulate_and_sense`, plus helpers for ECW/ESW validity and path-not-oper handling.
- Dependencies: uses `cdev->private->dma_area->irb` as the accumulator, static sense CCW from `io_subchannel_private->dma_area`, low-level `cio_start`, and FSM event injection via `dev_fsm_event(..., DEV_EVENT_VERIFY)`.
- Integration role: feeds the online interrupt path in `device_fsm.c`; the FSM depends on the accumulated IRB and `flags.dosense`/`flags.doverify` decisions made here.
- Risks: accumulation rules are architecture-specific and branch on nuanced SCSW flag combinations; incorrect changes here would distort what the device driver sees. Basic-sense retry/delay logic interacts with `DEV_STATE_W4SENSE`.
- Study notes: transport-mode IRBs bypass accumulation and are copied wholesale; command-mode interrupts are merged field-by-field with validity checks.
