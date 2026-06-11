# Research: sources/bpf-next/sound/pci/ctxfi/ct20k1reg.h

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ct20k1reg.h`
Purpose: exhaustive register/address map for the 20k1 X-Fi DSP/audio fabric. Important symbols: base/range constants for DSP RAMs, transport, mixer, SRC, DAIO, timers, GPIO, PLL, and SPDIF/I2S blocks; a few inline bit definitions such as `TIMR_IE/IP`; I2S slot constants `I2SA_L`…`I2SD_R`. Integration role: pure hardware ABI header consumed by the 20k1 backend and likely other low-level files. Risks/study notes: values are entirely magic-number driven; one visible anomaly is `YRAMINDOPERREFUP_ENDDSP3` pointing to `0x100DFC`, which differs from the surrounding DSP3 range and is worth validating against spec or later code usage.
