# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.h`
- Purpose: shared bridge-state definition for vidtv.
- Key symbols: `NUM_FE`, `VIDTV_PDEV_NAME`, `struct vidtv_dvb` with frontend, adapter, demux, I2C clients, mux, media-device, feed count/lock, streaming flag.
- Integration/risk/study notes: this struct is the hub joining bridge, demod, tuner, and mux code; comment notes one-frontend limitation. Minor visible issue: include guard ends with typo comment `VIDTV_BRIDG_H`.
