# Research: sources/bpf-next/drivers/staging/media/av7110/dvb_filter.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/dvb_filter.c`
Utility code for DVB audio/PES/TS handling: `dvb_filter_get_ac3info()` scans for AC3 syncwords and derives bitrate/frequency/frame size from lookup tables, while `dvb_filter_pes2ts_*` packetize PES payload into 188-byte TS packets with continuity counter and adaptation stuffing. It depends only on kernel string helpers and the shared definitions in `dvb_filter.h`; integration-wise it is reused by the AV7110 repacker and any PES-to-TS path. Visible risk: `sp8870_read_ber`-style issue does not apply here, but `dvb_filter_get_ac3info()` trusts table indexes from the frame header and `dvb_filter_pes2ts()` assumes caller-supplied PES boundaries are already valid.
