# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_tuner.h

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_tuner.h`
- Purpose: declares the bridge-supplied tuner configuration object, notably valid DVB-T/C/S frequency lists, mock delays, frontend pointer, and maximum tolerated frequency shift.
- Risks/study notes: `max_frequency_shift_hz` is only `u8`, which is unusually small for a value described in Hz and constrains the simulation’s resolution; the config is copied into the tuner device and later used by both lock calculation and signal-strength emulation.
