## `sources/bpf-next/sound/pci/es1938.c`
- ALSA PCI driver for ESS Solo-1 family (`ES1938/1946/1969`): probes PCI, exposes 2 playback engines + 1 capture stream, mixer controls, OPL3, MPU-401, optional gameport, and PM suspend/resume.
- Core state is `struct es1938`; low-level access is split across SB/mixer ports (`snd_es1938_mixer_*`), command-register I/O (`snd_es1938_*write/read/bits`), and built-in DMA setup (`snd_es1938_*_setdma`). `snd_es1938_reset()` performs the hardware bring-up sequence and fixed mixer programming.
- PCM integration is highly hardware-specific: playback substream `0` uses Audio2/DAC2, substream `1` uses Audio1/DAC1, and capture shares DMA1 with playback2, so `capture_open()` and playback substream `1` are mutually exclusive. Capture disables mmap and uses `snd_es1938_capture_copy()` because data lands at `dma_base + 1`.
- Key risks/study notes: the file documents real IRQ/timing quirks up front; pointer code contains defensive sanity checks because DMA registers return garbage mid-update; PM only saves a selected register set; `chip->revision` is printed into `card->longname` but is not populated anywhere visible here.

## `sources/bpf-next/sound/pci/es1968.c`
- ALSA driver for ESS Maestro 1/2/2E; it manages AC97 codecs, APU-based playback/capture, a constrained “wavecache” DMA engine, optional MPU/gameport/radio/input-device support, and selective PM.
- Important structures are `struct es1968` (global device state), `struct esschan` (one PCM stream’s APU/buffer/timer state), and `struct esm_memory` (custom DMA suballocator). Register access is heavily indirect and cached via `maestro_*`, `apu_*`, and `wave_*`.
- PCM setup maps ALSA streams onto APUs: playback uses sample-player APUs; capture uses input-mixer APUs feeding SRC APUs plus a required 512-byte mix buffer. The “Bob” timer (`snd_es1968_bob_*`) drives periodic servicing, and `snd_es1968_update_pcm()` converts hardware pointer deltas into ALSA period notifications.
- Key risks/study notes: the hardware only tolerates 28-bit PCI DMA and effectively one tight address window, so the file implements its own chunk allocator; `snd_es1968_suppress_jitter()` hardcodes APU `0/1` instead of `es->apu[]`, which is suspicious for multiple streams; `snd_es1968_capture_open()` can return after `snd_pcm_hw_constraint_pow2()` failure without obvious cleanup of allocated APUs/mixbuf in the visible path.

## `sources/bpf-next/sound/pci/fm801.c`
- ALSA driver for ForteMedia FM801/FM801-AU cards with PCM playback/capture, AC97 mixer, MPU-401, OPL3, and optional TEA575x radio; it also supports “tuner-only” cards with no primary AC97 codec.
- `struct fm801` stores direct-register state, software-tracked ping-pong DMA positions, codec handles, substream pointers, and tuner state. AC97 access is polled through `FM801_AC97_CMD/DATA`; playback/capture use two hardware DMA buffers (`BUF1/BUF2`) that are re-queued in the IRQ handler.
- Integration points: `snd_fm801_pcm()` builds one duplex PCM device, `snd_fm801_mixer()` layers custom digital/I2S/FM controls on top of AC97, `snd_fm801_chip_multichannel_init()` probes for a secondary codec on multichannel AU revisions, and TEA575x GPIO handling is compiled in behind `CONFIG_SND_FM801_TEA575X_BOOL`.
- Key risks/study notes: power-management save/restore uses 16-bit reads/writes even for registers named like `PLY_BUF1/BUF2` and `CAP_BUF1/BUF2`, so upper address bits are not preserved in the visible code; multichannel capability is inferred from PCI revision; tuner-only mode bypasses PCM/MIDI/OPL3 setup but still runs common chip init.

## `sources/bpf-next/sound/pci/ice1712/Makefile`
- Build glue for the ICE1712/ICE1724 ALSA drivers; it assembles shared codec support and board-specific objects into the final modules.
- `snd-ice17xx-ak4xxx-y := ak4xxx.o` builds a shared helper object; `snd-ice1712-y` collects legacy Envy24 code; `snd-ice1724-y` collects VT1724 plus many board backends such as `amp.o` and `aureon.o`.
- Module wiring is config-driven: `CONFIG_SND_ICE1712` produces `snd-ice1712.o` + shared `snd-ice17xx-ak4xxx.o`; `CONFIG_SND_ICE1724` produces `snd-ice1724.o` + the same shared helper.
- Study note: this file shows the integration boundary clearly: `amp.c`/`aureon.c` are not standalone drivers, they are board-support slices linked into the VT1724 core.

## `sources/bpf-next/sound/pci/ice1712/ak4xxx.c`
- Shared bridge between generic `snd_akm4xxx` codec support and ICE1712 GPIO bit-banging for AK4524/4528/4529/4355/4381-class codecs.
- Main entry points are `snd_ice1712_akm4xxx_init()`, `snd_ice1712_akm4xxx_free()`, and `snd_ice1712_akm4xxx_build_controls()`. The init path clones private bus wiring (`struct snd_ak4xxx_private`), installs default lock/unlock/write ops if absent, and calls `snd_akm4xxx_init()`.
- Low-level transport is `snd_ice1712_akm4xxx_write()`: it derives GPIO chip-select/clock/data behavior from the private wiring descriptor, constructs a 16-bit address+data frame, and clocks it out bit-by-bit while preserving/restoring GPIO status around transactions.
- Key risks/study notes: this file only implements writes, not codec reads; it enforces `chip < 4`; and there is an explicit comment that one chip-select case “doesn't handle `cif=1` yet,” so some wiring modes are intentionally incomplete.

## `sources/bpf-next/sound/pci/ice1712/amp.c`
- VT1724 board-support file for AMP AUDIO2000 and Chaintech AV-710 variants; it is narrowly focused on codec bring-up and a small AC97 tweak, not a full mixer implementation.
- `wm_put()` writes WM8728 registers over VT1724 I2C, and `snd_vt1724_amp_init()` sets `num_total_dacs/adcs` plus a small WM register init table for the AV-710 path. `snd_vt1724_amp_add_controls()` flips VT1616 AC97 register `0x5a` to route read outputs.
- Integration is via `snd_vt1724_amp_cards[]`, where each subvendor entry supplies `.chip_init` and `.build_controls` hooks to the common VT1724 core.
- Key risks/study notes: comments admit only “basic functionality” is used; AV-710 has an extra WM8728 on `PSDOUT4` but no visible user controls; behavior depends on `ice->eeprom.subvendor`, which is also complicated by the ID collision described in `amp.h`.

## `sources/bpf-next/sound/pci/ice1712/amp.h`
- Header for the AMP/AV-710 board backend: it declares subvendor IDs, a device-description string, WM8728 register constants, and `snd_vt1724_amp_cards[]`.
- `VT1724_SUBDEVICE_AUDIO2000` is deliberately defined as a dummy ID under the active branch, while `VT1724_SUBDEVICE_AV710` uses `0x12142417`; the comment notes both boards otherwise share the same real ID.
- `WM_DEV` and `WM_*` register constants are the protocol surface consumed by `amp.c`’s `wm_put()` initialization path.
- Study note: the dummy-ID workaround is the important design clue here; board selection cannot rely on PCI subvendor alone and must be resolved by higher-level VT1724 card matching logic.

## `sources/bpf-next/sound/pci/ice1712/aureon.c`
- Large VT1724 board backend for Terratec Aureon and Audiotrak Prodigy variants; it owns nonstandard GPIO/SPI/I2C/AC97 control paths, codec reset/init, board EEPROM templates, mixer construction, and PM resume glue.
- `struct aureon_spec` is the private software shadow: cached STAC9744 AC97 registers, CS8415 mux state, WM8770 master/per-DAC volume state, and PCA9554 output state. The file reuses `ice->akm[0].images[]` as a WM8770 register cache.
- Low-level buses are all manual: `aureon_pca9554_write()` bit-bangs PCA9554, `aureon_ac97_*()` talks to a Xilinx-mediated STAC9744 path, and `aureon_spi_*()` handles WM8770 and CS8415. Higher layers build extensive ALSA controls for DAC attenuation/mutes, ADC source/gain, AC97 passthrough controls, S/PDIF receiver state, headphone amp, deemphasis, and oversampling.
- Key risks/study notes: many reads are from software shadow rather than hardware (`aureon_ac97_read()`, `wm_get()`), so external state changes are invisible; board behavior is branchy across Sky/Space/Universe/Prodigy/LT/XT; `aureon_get_headphone_amp()` always checks `AUREON_HP_SEL` even though LT/XT writes use `PRODIGY_HP_SEL`, which looks inconsistent.

## `sources/bpf-next/sound/pci/ice1712/aureon.h`
- Header for the Aureon/Prodigy VT1724 backend: declares supported subvendor IDs, exported card table `snd_vt1724_aureon_cards[]`, and the GPIO bit assignments used by `aureon.c`.
- The device-description macro enumerates all supported board names; subvendor constants distinguish Aureon 5.1/7.1 models and Prodigy 7.1 / LT / XT.
- GPIO definitions encode three control domains: CS8415/WM8770 SPI lines, the custom AC97/Xilinx latch interface, and Prodigy-specific alternate wiring (`PRODIGY_*` bits).
- Study note: almost every interesting hardware transaction in `aureon.c` depends on these bit assignments, so this header is effectively the board ABI between generic VT1724 code and vendor-specific codec wiring.
