# Research: sources/bpf-next/drivers/media/firewire/firedtv-avc.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-avc.c`
- Purpose: AV/C and CMP protocol engine for FireDTV/FloppyDTV over IEEE 1394, including tuning, PID filtering, CA messaging, remote control registration, and point-to-point connection management.
- Important symbols: `struct avc_command_frame/avc_response_frame`; many AVC/vendor opcode constants; `avc_write()` sends FCP commands and waits on `avc_wait`; `avc_recv()` demultiplexes responses and RC notifications; tuning helpers `avc_tuner_tuneqpsk`, `avc_tuner_dsd_dvb_c`, `avc_tuner_dsd_dvb_t`; CA helpers `avc_ca_*`; CMP helpers `cmp_establish_pp_connection()`/`cmp_break_pp_connection()`.
- Dependencies: `struct firedtv` from `firedtv.h`, low-level FireWire I/O wrappers `fdtv_read/write/lock`, DVB property enums, workqueues, mutexes, waitqueues, CRC32.
- Integration role: central control-plane module for the whole FireDTV stack; almost all high-level operations in other `firedtv-*` files route through here.
- Risks: heavy reliance on packed, hand-built protocol frames and magic byte layouts; many `FIXME` comments around response validation and resource allocation; some operations only partially validate lengths and contents; timing is based on sleeps/timeouts; CA object length parsing is simplistic.
- Study notes: read this file first for device semantics. The DVB-S path uses a vendor-specific QPSK command, while DVB-C/T use standard DSD/DSIT-style multiplex selection.
