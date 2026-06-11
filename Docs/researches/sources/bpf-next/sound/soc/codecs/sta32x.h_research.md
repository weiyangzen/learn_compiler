# Research: sources/bpf-next/sound/soc/codecs/sta32x.h

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/sta32x.h`
- Purpose: private register and bitfield header for the STA32x driver, including coefficient-table index definitions.
- Important symbols/config: register addresses `STA32X_CONFA`..`STA32X_FDRC2`; control-field masks/shifts for audio interface, automode, limiter, coefficient update commands, and channel/output mapping; coefficient slot constants such as `STA32X_C1_BQ_BASE` and `STA32X_C3_MIX2`.
- Dependencies/integration/risks/study notes: this header is tightly coupled to the coefficient-control implementation in `sta32x.c`. The `CFUD` bits and coefficient index constants are the most important pieces for understanding the manual DSP upload path.
