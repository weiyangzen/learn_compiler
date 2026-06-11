# Research: sources/bpf-next/sound/soc/codecs/da7219-aad.c

Source group: `group-004285-009cac1a189d`
Grouped report: `Docs/researches/groups/group-004285-009cac1a189d_research.md`

## `sources/bpf-next/sound/soc/codecs/da7219-aad.c`
- Purpose: accessory detect (AAD) companion driver for DA7219. It handles jack insertion/removal, 4-pole headset button detection, headphone-vs-lineout discrimination, firmware property parsing, and suspend/resume behavior around the codec’s accessory block.
- Important symbols: `da7219_aad_jack_det()` binds/unbinds an ALSA jack and toggles `DA7219_ACCDET_EN_MASK`; `da7219_aad_irq_thread()` is the main event state machine; `da7219_aad_btn_det_work()` raises mic bias and enables button detection; `da7219_aad_hptest_work()` temporarily reconfigures the audio path and tone generator to classify output as `SND_JACK_HEADPHONE` or `SND_JACK_LINEOUT`; `da7219_aad_fw_to_pdata()` converts child-node firmware properties into `da7219_aad_pdata`; `da7219_aad_init()/exit()/probe()` allocate state, workqueue, IRQ, and pdata.
- Dependencies/configuration: relies on `snd_soc_component_*`, DAPM pin forcing for `"Mic Bias"`, `regmap`, `clk_prepare_enable()` for optional `mclk`, and enums/macros from `da7219.h`, `da7219-aad.h`, and public `<sound/da7219-aad.h>`. Firmware properties are read from child node `da7219_aad` with `dlg,*` keys.
- Integration role: plugs into the main codec via `da7219->aad`, shares `ctrl_lock`/`pll_lock`, updates codec registers directly, and reports standardized jack/button events back into ALSA jack reporting.
- Risks: heavy use of asynchronous work plus IRQ cancellation makes race handling central; validity depends on `jack_inserted` checks and timely `cancel_*_sync()`. Several “magic” register accesses (`0xFB`, `0xF0`, `0x75`) are hardware-specific and undocumented in this file. HP test rewrites many live audio registers and depends on regcache restore order being correct.
- Study notes: trace the lifecycle `probe -> init -> set_jack -> IRQ/workqueue -> suspend/resume`. Pay attention to how 4-pole detection diverges into button mode while 3-pole detection runs the HP impedance/tone-generator test.
