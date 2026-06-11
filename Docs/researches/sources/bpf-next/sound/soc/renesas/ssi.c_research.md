# Research: sources/bpf-next/sound/soc/renesas/ssi.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/renesas/ssi.c`
- Purpose: Older SuperH SSI CPU DAI driver for SH7760/SH7780, exposing simplex I2S/TDM-ish capabilities with direct register programming and DMA enable bits.
- Important symbols: Global `ssi_cpu_data[]` hard-codes MMIO bases per SoC; `ssi_hw_params()` derives channel count, DWL, and SWL into `SSICR`; `ssi_set_fmt()` encodes I2S/left/right-justified, gating, inversion, and master/slave bits.
- Dependencies/integration: Pure register-level driver with static MMIO addresses and no DT/probe resources; registered as platform driver `"sh4-ssi-dai"` and component `"sh4-ssi"`.
- Integration role: Provides one or two DAIs (`ssi-dai.0`, optionally `.1`) used by separate machine/platform PCM pieces.
- Risks/study notes: No locking around `inuse` or register access; comments explicitly state full duplex is impossible on this hardware; `ssi_set_clkdiv()`/`ssi_set_sysclk()` just cache/program dividers and assume external board-level clock correctness.
