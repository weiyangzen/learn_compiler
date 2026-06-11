# Research: sources/bpf-next/drivers/scsi/st.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/st.h`
- Purpose: shared state definitions for the tape driver.
- Important symbols: `struct st_cmdstatus` for normalized sense/result data; `struct st_request` for one in-flight SCSI op; `struct st_buffer` for reserved pages, direct-I/O mappings, and transfer bookkeeping; `struct st_modedef` and `struct st_partstat` for per-mode/per-partition state; `struct scsi_tape_stats`; `struct scsi_tape` as the master device object; numerous constants for modes, eof states, ready states, door lock states, and option bits.
- Dependencies: completion, mutex, kref, and SCSI command definitions.
- Integration role: defines the persistent state machine that `st.c` manipulates across open/read/write/ioctl/remove.
- Risks: many small fields are `unsigned char` state flags, so invalid combinations are possible and must be controlled by code; `#if DEBUG` fields change structure shape at compile time.
- Study notes: `ST_EOD_1`/`ST_EOD_2`/`ST_EOD` encode multi-step end-of-data semantics, and `use_pf` tracks MODE SELECT page-format compatibility probing.
