# Research: sources/bpf-next/drivers/usb/misc/legousbtower.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/legousbtower.c`
- Purpose: character-device driver for the LEGO USB Tower, with packetized interrupt I/O semantics tuned for legacy leJOS/NQC tooling.
- Important symbols/config: module parameters `read_buffer_size`, `write_buffer_size`, `packet_timeout`, `read_timeout`, `interrupt_in_interval`, `interrupt_out_interval`; vendor requests `LEGO_USB_TOWER_REQUEST_RESET` and `LEGO_USB_TOWER_REQUEST_GET_VERSION`; `struct lego_usb_tower`.
- Dependencies: interrupt URBs, vendor control transfers, wait queues, poll, and a USB minor class with custom devnode path.
- Integration role: probe fetches firmware version, open resets the tower and starts the read URB, reads may wait for “packet completion” based on inactivity, and writes submit one interrupt-out URB at a time.
- Risks: packetization is heuristic and delay-based, so latency and framing correctness depend on `packet_timeout`; read-buffer compaction is linear-time per read; disconnect/open state is coordinated manually through `disconnected`, `open_count`, and poisoned URBs.
- Study notes: this driver is closer to a protocol adapter than a raw endpoint bridge, because it deliberately reshapes read timing to satisfy legacy packet expectations.
