# Research: sources/bpf-next/sound/soc/sdca/sdca_ump.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_ump.c`
- Purpose: Helper layer for SDCA UMP message buffers, including ownership checks, buffer reads/writes, and timeout work scheduling.
- Key symbols: `sdca_ump_get_owner_host()` and `sdca_ump_set_owner_device()` implement ownership transitions; `sdca_ump_read_message()`/`write_message()` validate offset/length against the parsed UMP range and perform raw regmap transfers; timeout helpers wrap delayed work scheduling/cancelation.
- Dependencies/integration: used by FDL and HID flows, with message-buffer geometry coming from parsed control ranges.
- Risks/study notes: only direct UMP mode is supported for writes; callers must enforce correct host/device ownership protocol, this file does not recover from misuse beyond returning errors.
