# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622-aud.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-aud.c`
- Purpose: MT7622 audio subsystem gate driver, with child-device population after clock-provider registration.
- Important symbols/config: Four gate-register groups (`audio0`..`audio3`) and `audio_clks[]` spanning AFE, HDMI/SPDIF/APLL, I2S, ASRC, buffer, DAI, and memory ASRC blocks.
- Dependencies/integration: Uses `mtk_clk_simple_probe`, then `devm_of_platform_populate()` to instantiate child devices under the audio node. Parents such as `a1sys_hp_sel`, `asm_h_sel`, and `apll1_ck_sel` come from topckgen.
- Risks: Failure after simple probe requires explicit rollback; the file handles this. Child population makes this more than a passive provider and couples it to DT subnode layout.
- Study notes: The only file here that explicitly populates OF children, which matters for audio sub-block bring-up.
