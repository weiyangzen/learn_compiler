# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.c`
Purpose: host-side ISH firmware loading path introduced for newer platforms, using a loader client and DMA fragments. Important symbols: `loader_xfer_cmd()`, firmware filename selection in `request_ish_firmware()`, DMA fragment prep/release, manifest scanning/version extraction, and `ishtp_loader_work()` retry loop.

Dependencies/integration: invoked from HBM startup when loader capability bit is present; depends on `loader.h` wire structs, `hbm.h` loader client address, DMA coherent allocation, DMI data, firmware API, and `ishtp_write_message()`. Risks/study notes: correctness hinges on loader command/response matching, timeout/retry behavior, DMA fragment sizing, and firmware naming fallback order; DMI-derived CRC naming is a notable platform-selection mechanism.
