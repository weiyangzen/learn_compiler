## `sources/bpf-next/sound/pci/azt3328.c`
- Purpose: ALSA PCI driver for Aztech AZF3328/PCI168-class cards, covering PCM playback/capture, I2S-out, mixer, MPU401 MIDI, OPL3, timer, optional gameport, and suspend/resume.
- Important symbols/configuration: `AZF_USE_AC97_LAYER` selects AC97-emulation mixer path; `struct snd_azf3328` is the device state; `struct snd_azf3328_codec_data` models the three codec blocks; module params `index`, `id`, `enable`, `seqtimer_scaling`; probe table `snd_azf3328_ids`; PM ops `snd_azf3328_pm`.
- Dependencies/integration: uses ALSA core/PCM/timer/rawmidi/MPU401/OPL3/AC97, Linux PCI/gameport/DMA APIs, and register definitions from `azt3328.h`. `snd_azf3328_create()` wires BARs, IRQ, mixer, and codec init; probe adds MIDI, timer, PCM, OPL3, and gameport before registering the card.
- Risks: hardware is explicitly reverse-engineered; many register semantics are guessed; AC97 is emulated via register remapping and fake capability/vendor responses; DMA setup assumes exactly two periods and `buffer_bytes == 2 * period_bytes`; pause triggers are unimplemented; locking is mostly a single `reg_lock`, and comments admit race concerns around stream activity.
- Study notes: the most driver-specific logic is in `snd_azf3328_mixer_ac97_map_reg_idx()`, `snd_azf3328_codec_setfmt()`, `snd_azf3328_pcm_trigger()`, timer scaling, and `shadow_reg_ctrl_6AH` handling for the write-only power/gameport register.

## `sources/bpf-next/sound/pci/azt3328.h`
- Purpose: reverse-engineered hardware map for AZF3328, defining control/gameport/MPU/OPL3/mixer register offsets, bitfields, supported sample-rate encodings, and small driver helper constants.
- Important symbols/configuration: codec DMA registers (`IDX_IO_CODEC_*`), sound-format bits (`SOUNDFORMAT_*`), timer/IRQ registers (`IDX_IO_TIMER_VALUE`, `IDX_IO_IRQSTATUS`), gameport registers (`IDX_GAME_*`), mixer layout (`IDX_MIXER_*`), `enum azf_freq_t`, and `AZF_ALIGN()` for PM save/restore sizing.
- Dependencies/integration: this header is the ABI between the driver and the device; `azt3328.c` depends on these constants for DMA programming, interrupt ACKs, mixer access, timer setup, and PM state capture.
- Risks: many fields are marked unknown, suspected, or write-only; comments show behavior was inferred empirically, so consumers must treat bit meanings as unstable assumptions rather than authoritative vendor definitions.
- Study notes: the header makes clear that the mixer is not AC97-layout compatible, which explains the custom AC97 register translation in the `.c` file.

## `sources/bpf-next/sound/pci/bt87x.c`
- Purpose: ALSA capture driver for Brooktree Bt878/Bt879 audio blocks, supporting analog or digital input depending on board model.
- Important symbols/configuration: MMIO register offsets `REG_*`; interrupt bits `INT_*`; FIFO/control bits `CTL_*`; RISC DMA instruction encoding `RISC_*`; board metadata `struct snd_bt87x_board`; runtime state `struct snd_bt87x`; module params `digital_rate` and `load_all`; allowlist `snd_bt87x_ids` and `denylist`.
- Dependencies/integration: uses ALSA PCM/control APIs plus PCI/MMIO/DMA; builds a scatter-gather RISC program in `snd_bt87x_create_risc()`; `snd_bt87x_create()` maps BAR0 and installs IRQ; probe chooses board config, creates one or two capture PCMs, and optional analog mixer controls.
- Risks: unknown boards default to guessed digital rate/config; the driver only allows one opened stream (`opened` bit); pointer reporting is interrupt-derived (`current_line`) rather than a direct hardware byte counter; parity-error handling may disable some interrupt sources after repeated observations.
- Study notes: the core logic is the board-detection path, `snd_bt87x_create_risc()`, analog vs digital hardware setup, and the interrupt path that reconciles expected versus reported RISC block progress.

## `sources/bpf-next/sound/pci/ca0106/Makefile`
- Purpose: build recipe for the CA0106 ALSA driver split across main, mixer, MIDI helper, and optional procfs support.
- Important symbols/configuration: `snd-ca0106-y := ca0106_main.o ca0106_mixer.o ca_midi.o`; `snd-ca0106-$(CONFIG_SND_PROC_FS) += ca0106_proc.o`; `obj-$(CONFIG_SND_CA0106) += snd-ca0106.o`.
- Dependencies/integration: proc support is compile-time gated by `CONFIG_SND_PROC_FS`; the whole driver is gated by `CONFIG_SND_CA0106`.
- Risks: none in logic, but this file shows `ca0106_proc.c` is optional and should not be assumed present in all builds.
- Study notes: `ca_midi.o` is a required internal dependency even though its source is not included in this work item.

## `sources/bpf-next/sound/pci/ca0106/ca0106.h`
- Purpose: central hardware/register definition header for Creative CA0106-family devices, plus core driver structs and function declarations shared across the CA0106 driver split.
- Important symbols/configuration: PCI register block (`CA0106_PTR`, `CA0106_DATA`, `CA0106_IPR`, `CA0106_HCFG`, `CA0106_GPIO`, AC97 ports); indexed registers (`PLAYBACK_*`, `CAPTURE_*`, `SPCS*`, `CAPTURE_SOURCE`, `PLAYBACK_VOLUME*`, `EXTENDED_INT*`, `SPI`, `I2C_*`); SPI/I2C ADC/DAC constants; output channel IDs; `struct snd_ca0106`, `struct snd_ca0106_channel`, `struct snd_ca0106_pcm`, and per-board `struct snd_ca0106_details`.
- Dependencies/integration: included by `ca0106_main.c`, `ca0106_mixer.c`, and `ca0106_proc.c`; also includes `ca_midi.h` for the embedded MIDI helper state.
- Risks: many constants are documented with reverse-engineered comments or “unknown” labels; several controls are global rather than per-stream/per-channel, so callers must understand shared state boundaries.
- Study notes: the board descriptor fields `ac97`, `gpio_type`, `i2c_adc`, and `spi_dac` drive most model-specific behavior in the implementation.

## `sources/bpf-next/sound/pci/ca0106/ca0106_main.c`
- Purpose: main CA0106 ALSA driver implementation for card discovery, register access, chip init, PCM, AC97, MIDI, IRQ handling, and PM.
- Important symbols/configuration: board table `ca0106_chip_details`; hardware capabilities `snd_ca0106_playback_hw` / `snd_ca0106_capture_hw`; indexed register helpers `snd_ca0106_ptr_read/write`; serial-bus helpers `snd_ca0106_spi_write()` and `snd_ca0106_i2c_write()`; per-stream open/prepare/trigger/pointer ops; card init `ca0106_init_chip()`; probe path `snd_ca0106_create()` / `__snd_ca0106_probe()`.
- Dependencies/integration: relies on `ca0106.h`, AC97 layer, ALSA PCM/core/info, PCI DMA, and the separate mixer/proc/MIDI helper modules. Probe creates four duplex PCM devices, optional AC97 mixer, custom mixer layer, MIDI A, and optional proc entries before registering the card.
- Risks: comments document known unload/stability issues and incomplete feature coverage; several settings are global (`HCFG_*`, some SPDIF/rate bits) even when manipulated from per-substream paths; `snd_ca0106_pcm_prepare_playback()` writes `PLAYBACK_PERIOD_SIZE` and then immediately writes `0`; interrupt dispatch assumes simple half/full-period masks; many `FIXME` markers indicate incomplete understanding of DMA stop and format/rate interactions.
- Study notes: follow `ca0106_init_chip()` first for default routing/muting/GPIO/I2C/SPI policy, then `snd_ca0106_pcm_prepare_*()` and `snd_ca0106_interrupt()` for the active audio path.

## `sources/bpf-next/sound/pci/ca0106/ca0106_mixer.c`
- Purpose: CA0106 mixer/control layer, combining custom playback/capture/SPDIF/I2C/SPI controls with existing AC97 controls and virtual master controls.
- Important symbols/configuration: routing helpers `ca0106_spdif_enable()`, `ca0106_set_capture_source()`, `ca0106_set_i2c_capture_source()`, `ca0106_set_capture_mic_line_in()`; IEC958 get/put handlers; volume handlers for pointer registers and I2C ADC gain; SPI DAC mute controls; control tables `snd_ca0106_volume_ctls` and `snd_ca0106_volume_i2c_adc_ctls`; suspend tables `saved_volumes`.
- Dependencies/integration: depends on `snd_ca0106_ptr_read/write`, `snd_ca0106_i2c_write`, and `snd_ca0106_spi_write` from the main file; augments or renames AC97-created controls, then adds CA0106-native controls and virtual masters in `snd_ca0106_mixer()`.
- Risks: shared SPDIF mode flips global routing/GPIO state; stream/default IEC958 values are deliberately mirrored for compatibility and noted as unsafe; board-specific GPIO and I2C capture switching logic is model-sensitive; control rename/remove logic assumes the AC97 controls exist under specific names.
- Study notes: the follower arrays show how “Master Playback” is synthesized over multiple analog/SPDIF controls; the file is also where board feature flags (`i2c_adc`, `spi_dac`, `gpio_type`) visibly branch control exposure.

## `sources/bpf-next/sound/pci/ca0106/ca0106_proc.c`
- Purpose: optional procfs/debug support for CA0106, exposing SPDIF-input status decoding and raw register/I2C inspection and mutation hooks.
- Important symbols/configuration: `snd_ca0106_proc_dump_iec958()` decodes consumer/professional IEC958 status; `snd_ca0106_proc_iec958()` reports lock/sample-rate state from `SAMPLE_RATE_TRACKER_STATUS` and `SPDIF_INPUT_STATUS`; `snd_ca0106_proc_reg_read*` and `snd_ca0106_proc_reg_write*` expose raw MMIO/indexed registers; `snd_ca0106_proc_i2c_write()` forwards user writes to the ADC I2C path.
- Dependencies/integration: built only when `CONFIG_SND_PROC_FS` is enabled; initialized from `snd_ca0106_proc_init()` in the main driver.
- Risks: these proc endpoints are effectively hardware-debug backdoors; malformed writes can perturb device state. Validation is minimal, and `snd_ca0106_proc_i2c_write()` uses `if ((reg <= 0x7f) || (val <= 0x1ff))`, which is permissive enough to pass partially invalid input.
- Study notes: this file is valuable for reverse engineering because it reveals which runtime registers the author considered worth inspecting, especially the indexed register banks `0x00-0x7f` and SPDIF status paths.
