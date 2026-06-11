# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dtv.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dtv.h`
Defines generic DTV enums shared by DVB-T and DVB-T2 code: `enum cxd2880_dtv_sys` and `enum cxd2880_dtv_bandwidth`. Values encode bandwidth in MHz for most entries, with `1.7 MHz` as a special case. This header is used pervasively in tune/monitor interfaces and state tracking. Risk is low; it mainly standardizes mode selection and bandwidth-dependent arithmetic.
