# Research: sources/bpf-next/include/uapi/linux/gpib.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gpib.h`
Purpose: Common status/flag definitions for the GPIB userspace API.
Important symbols: `ibsta_bit_numbers`, `ibsta_bits`, EOS flags `REOS/XEOS/BIN`, bus control-line bitmasks, parallel-poll bits, and `gpib_events`.
Dependencies/integration: Pure constant header with no includes; paired with `gpib_ioctl.h` for actual ioctl transport.
Risks/study notes: Bit positions are ABI-defining because userspace interprets returned `ibsta` masks directly; `device_status_mask` vs `board_status_mask` documents two different status domains.
