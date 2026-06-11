# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-dvb.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-dvb.c`
- Purpose: DVB support for cards with digital transport streams, including frontend attachment, stream start/stop hooks, and special demod/tuner firmware handling.
- Important configuration: per-board frontend configs for `s5h1409`, `s5h1411`, `tda18271`, `zl10353`, `mt352`, `xc2028`, `mxl5005s`; firmware file `dvb-cx18-mpc718-mt352.fw` is required for one MT352-based board variant.
- Key flows: `cx18_dvb_register()` sets up the DVB adapter, demux, dmxdev, frontends, and feed lock; `cx18_dvb_start_feed()` ensures core firmware is initialized, configures TS port mode for serial boards, and starts the TS encode stream on first feed; `dvb_register()` attaches board-specific demod/tuner combinations and enables the TS demux clock.
- Dependencies/integration: consumes stream infrastructure, card type IDs, GPIO tuner reset callback, Linux DVB framework APIs, and external demod/tuner drivers.
- Risks/study notes: board support is heavily table-driven and asymmetric across bus 0 vs bus 1; MT352 init depends on opaque firmware-derived register pairs; TS port signaling assumptions differ by card and are only partially documented in code comments.
