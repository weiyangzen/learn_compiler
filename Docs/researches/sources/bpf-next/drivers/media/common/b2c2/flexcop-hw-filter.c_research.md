# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-hw-filter.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-hw-filter.c`
- Purpose: programs FlexCop hardware TS filtering state: per-PID filters, group/full-TS mode, null filtering, MAC filtering, and stream enable/disable.
- Important symbols: `flexcop_pid_feed_control()` is the exported demux hook; `flexcop_hw_filter_init()` clears PID slots and installs default filter state; `flexcop_pid_control()` maps logical feed indexes onto the first 6 fixed PID registers plus optional indexed PID slots; `pid_ctrl(...)` is the register-update macro for the first six special PID registers.
- Dependencies: relies on `struct flexcop_device` callbacks `read_ibi_reg`/`write_ibi_reg`, hardware capability flags like `skip_6_hw_pid_filter` and `has_32_hw_pid_filter`, and DVB core `struct dvb_demux_feed`.
- Integration role: called from `flexcop.c` demux `start_feed`/`stop_feed`; also cooperates with device-specific `stream_control()` and block reset helpers to switch hardware between filtered mode and full transport-stream delivery.
- Risks: `feedcount`/`extra_feedcount` must stay balanced across start/stop calls; PID `0x2000` is treated specially as “whole stream”; the first six hardware PID filters are known-buggy on some boards and are skipped by index remapping; disabling the last feed resets block 300 and reinitializes filters, so stale state is intentionally discarded.
- Study notes: “full TS” is implemented via `pid_filter_30c` group mask control, not by disabling receive entirely; disabling a PID writes `0x1fff`, the DVB null PID sentinel used here as an unused slot marker.
