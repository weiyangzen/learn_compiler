# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.c`
DVB-T monitoring counterpart to the DVB-T2 monitor file. It implements sync-state reads, mode/guard parsing, carrier offset, TPS parsing, packet error counts, spectrum sense, SNR, sampling offset, and SSI, with `is_tps_locked` as a local validity gate and diversity fallback for several calls. Dependencies are the common monitor layer, DVB-T schemas, and `linux/int_log.h`. Risks/study notes: many calculations depend on a TPS-lock prerequisite rather than mere sync, and SSI is derived from TPS constellation/code-rate tables, so malformed or reserved TPS values are treated as invalid.
