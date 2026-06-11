# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.h`
Header exporting the DVB-T monitor API. It covers status, offsets, TPS info, error counts, spectrum sense, SNR, sampling offset, and SSI for both single and diversity contexts. Integration role is similar to the DVB-T2 monitor header. The split between monitor headers and control headers keeps tune logic from embedding all decoding details directly.
