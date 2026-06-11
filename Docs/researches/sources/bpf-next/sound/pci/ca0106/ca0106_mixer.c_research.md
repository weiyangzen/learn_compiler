# Research: sources/bpf-next/sound/pci/ca0106/ca0106_mixer.c

Source group: `group-004239-450d2e2ba9b1`
Grouped report: `Docs/researches/groups/group-004239-450d2e2ba9b1_research.md`

## `sources/bpf-next/sound/pci/ca0106/ca0106_mixer.c`
- Purpose: CA0106 mixer/control layer, combining custom playback/capture/SPDIF/I2C/SPI controls with existing AC97 controls and virtual master controls.
- Important symbols/configuration: routing helpers `ca0106_spdif_enable()`, `ca0106_set_capture_source()`, `ca0106_set_i2c_capture_source()`, `ca0106_set_capture_mic_line_in()`; IEC958 get/put handlers; volume handlers for pointer registers and I2C ADC gain; SPI DAC mute controls; control tables `snd_ca0106_volume_ctls` and `snd_ca0106_volume_i2c_adc_ctls`; suspend tables `saved_volumes`.
- Dependencies/integration: depends on `snd_ca0106_ptr_read/write`, `snd_ca0106_i2c_write`, and `snd_ca0106_spi_write` from the main file; augments or renames AC97-created controls, then adds CA0106-native controls and virtual masters in `snd_ca0106_mixer()`.
- Risks: shared SPDIF mode flips global routing/GPIO state; stream/default IEC958 values are deliberately mirrored for compatibility and noted as unsafe; board-specific GPIO and I2C capture switching logic is model-sensitive; control rename/remove logic assumes the AC97 controls exist under specific names.
- Study notes: the follower arrays show how “Master Playback” is synthesized over multiple analog/SPDIF controls; the file is also where board feature flags (`i2c_adc`, `spi_dac`, `gpio_type`) visibly branch control exposure.
