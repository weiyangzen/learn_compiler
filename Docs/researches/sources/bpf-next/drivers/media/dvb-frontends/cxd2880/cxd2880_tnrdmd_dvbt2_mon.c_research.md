# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.c`
Large DVB-T2 monitoring module that reads frozen register snapshots and converts them into semantic measurements. It covers sync state, carrier offset, L1-pre/L1-post parsing, version/profile/ofdm/PLP/BB header extraction, data PLP error/change indicators, spectrum sense, SNR, packet error counts, sampling offset, QAM/code-rate, and SSI; many paths use `slvt_freeze_reg`/`slvt_unfreeze_reg` and fall back to the sub-device in diversity mode. Dependencies include common monitor helpers, DVB-T2 schemas, and `linux/int_log.h` for fixed-point logarithms. Main risks are register-validity timing and error semantics: many functions return `-EAGAIN` when the demod state has not matured enough, so callers must treat monitor reads as opportunistic rather than always-available.
