# Research: sources/bpf-next/include/sound/sdca_ump.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdca_ump.h`
- Purpose: API for SDCA UMP-style message ownership and buffered message transfer.
- Important symbols/config: owner handoff helpers `sdca_ump_get_owner_host()` and `sdca_ump_set_owner_device()`; message transport helpers `sdca_ump_read_message()` and `sdca_ump_write_message()` parameterized by offset/length selector controls; timeout helpers operate on `struct delayed_work`.
- Dependencies/integration/risk: sits between function/entity/control metadata and regmap-backed mailbox/message buffers. Risk is protocol sequencing: ownership, offsets, lengths, and timeout handling must align with the control tables in `sdca_function.h` or message exchange will race or corrupt state.
