# Research: sources/bpf-next/drivers/media/pci/ngene/ngene-dvb.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/ngene-dvb.c`
- Purpose: DVB-facing helpers for nGene TS input/output, CI device file operations, SW demux init, and CI-related TS offset repair.
- Important symbols/config: module param `ci_tsfix`; CI device fops (`ts_read`, `ts_write`, `ts_poll`); TS helpers `swap_buffer()`, `tsin_find_offset()`, `tsin_exchange()`, `tsout_exchange()`; feed control (`ngene_start_feed()`, `ngene_stop_feed()`).
- Dependencies/integration: used by `ngene-core.c` via `set_transfer()` and demux registration; `ngene_dvbdev_ci` is registered for CI-capable channels; ringbuffer access depends on `struct ngene` fields defined in `ngene.h`.
- Risks/study notes: `tsin_exchange()` contains nontrivial repair logic for CI-induced packet misalignment on channel 2 only; if `ci_tsfix` is disabled, malformed packet boundaries are just stripped by filler detection; flow control is ringbuffer-based and can silently drop data when free space is insufficient.
