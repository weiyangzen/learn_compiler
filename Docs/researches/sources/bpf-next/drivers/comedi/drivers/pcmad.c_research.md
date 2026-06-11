# Research: sources/bpf-next/drivers/comedi/drivers/pcmad.c

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/pcmad.c`
Purpose: minimal AI-only driver for Winsystems PCM-A/D12 and PCM-A/D16. Important symbols/config: tiny board table with `ai_maxdata`, status/LSB/MSB registers, `pcmad_ai_eoc`, and `pcmad_ai_insn_read`; configuration controls single-ended vs differential mode and unipolar vs bipolar encoding.

Integration role: exposes a single AI subdevice using polling conversions and simple postprocessing for 12-bit right-shifted data and bipolar two’s-complement munging. Risks/study notes: comments describe options `[2]` and `[3]`, but `attach` uses `it->options[1]` to choose differential mode and `it->options[2]` for range polarity, so study config indexing carefully before assuming documentation and code match.
