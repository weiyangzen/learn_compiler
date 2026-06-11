# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt2.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt2.h`
Large DVB-T2 schema header defining profile/version/S1-S2 interpretations, guard/mode/bandwidth enums, PLP/L1 structures, and BB header decoding targets. It is the type backbone for DVB-T2 monitoring and tuning, especially `cxd2880_dvbt2_l1pre`, `...plp`, `...ofdm`, and `...bbheader`. Dependencies are purely structural but wide-ranging across `tnrdmd_dvbt2*.c`. Risk/study note: many enums include `UNKNOWN` and reserved values, which is necessary because the monitor code can surface incomplete or not-yet-validated raw states.
