# Research: sources/bpf-next/sound/core/seq/seq_ump_client.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_ump_client.c`
- Purpose: bind a UMP rawmidi endpoint to sequencer clients/ports, exposing one endpoint port plus one port per UMP group and forwarding UMP packets between rawmidi and the sequencer.
- Important symbols: `struct seq_ump_client`, `seq_ump_input_receive()`, `seq_ump_process_event()`, per-direction open/close helpers, `fill_port_info()`, `seq_ump_group_init()`, `create_ump_endpoint_port()`, notification callbacks in `seq_ump_ops`.
- Dependencies: `sound/ump.h`, rawmidi kernel APIs, sequencer device bus, kernel-client APIs, and system notifications for endpoint/block changes.
- Integration role: probe creates a sequencer kernel client per UMP endpoint, allocates group ports (1-based group mapping, endpoint port 0), publishes endpoint/block info through the sequencer client, and reacts to FB/EP/protocol changes.
- Risks/study notes: `update_port_infos()` only compares old/new `capability` and `name`, so pure changes in `direction`, `flags`, or other fields can be missed; `seq_ump_process_event()` writes raw bytes to rawmidi without checking short-write/error returns.
