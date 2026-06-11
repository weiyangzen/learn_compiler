## `sources/bpf-next/sound/pci/ice1712/ice1724.c`
- Core ALSA PCI driver for VT1724/VT1720 chips. It owns probe/remove/PM flow, generic register programming, IRQ handling, PCM/MIDI wiring, AC97 access, GPIO/I2C helpers, EEPROM loading, and mixer/control creation; board-specific files plug in through `struct snd_ice1712_card_info` tables in `card_tables[]`.
- Important symbols are the module params (`index`, `id`, `enable`, `model`), the PCI ID table `snd_vt1724_ids[]`, generic clock hooks (`stdclock_*`, `snd_vt1724_set_pro_rate()`), PCM register descriptors `struct vt1724_pcm_reg`, rawmidi ops, SPDIF control encoders/decoders, and the board-dispatch path in `__snd_vt1724_probe()`. EEPROM data drives runtime capabilities like DAC/ADC count, SPDIF presence, GPIO defaults, and allowed rate constraints.
- Integration points are extensive: ALSA PCM/rawmidi/control/proc APIs, low-level MMIO/PIO macros from `ice1712.h`/`envy24ht.h`, per-board callbacks such as `chip_init`, `build_controls`, `gpio.set_pro_rate`, `spdif.ops.*`, and codec arrays `ice->akm[]`. The file also exports reusable I2C helpers `snd_vt1724_read_i2c()` / `snd_vt1724_write_i2c()` used by board drivers.
- Notable risks are global module-wide rate policy variables (`PRO_RATE_LOCKED`, `PRO_RATE_RESET`, `PRO_RATE_DEFAULT`) affecting all cards, heavy dependence on EEPROM correctness, raw register loops with timeout fallbacks, and several hardware quirks handled defensively rather than cleanly (for example the “mysterical” persistent `MPU_TX` IRQ and FIFO error masking).
- Study notes: follow the probe path in order: `snd_vt1724_create()` -> EEPROM read -> generic chip init -> board `chip_init()` -> generic/default clock hook installation -> PCM devices -> mixers/controls -> optional MIDI. For runtime behavior, `snd_vt1724_interrupt()` plus `snd_vt1724_set_pro_rate()` are the main coordination points.

## `sources/bpf-next/sound/pci/ice1712/juli.c`
- Board support for ESI Juli@. It replaces the generic clock model with GPIO/Xilinx-controlled clocking, initializes an AK4114 S/PDIF receiver and AK4358 DAC path, adds mute/monitor controls, and constrains capture rate to detected S/PDIF input rate when external clocking is active.
- Key symbols are `struct juli_spec`, the GPIO bit map for clock and monitor routing, `juli_rates_info`, `juli_set_rate()` / `juli_set_spdif_clock()`, AK4114 read/write callbacks, and `juli_akm_set_rate_val()` which reprograms both AK4358 and AK5385-related GPIOs on rate changes.
- Dependencies and integration are through generic `snd_vt1724_*` I2C helpers, `snd_ak4114_*`, `snd_ice1712_akm4xxx_*`, and board hooks set in `juli_init()` (`ice->hw_rates`, `ice->is_spdif_master`, `ice->spdif.ops.open`, PM callbacks, EEPROM override). `juli_add_controls()` layers board controls on top of generic AKM controls and a virtual master.
- Risks/study notes: analog daughterboard detection is hard-forced on (`spec->analog = 1`), input monitor behavior is explicitly called unreliable in comments, and the clock path is highly board-specific, so GPIO semantics matter more than the generic VT1724 rate register here. Read the large header comment first; it explains why Juli diverges from the standard driver model.

## `sources/bpf-next/sound/pci/ice1712/juli.h`
- Tiny board descriptor header for Juli@ support.
- Important definitions are `JULI_DEVICE_DESC`, the subvendor ID `VT1724_SUBDEVICE_JULI`, and the exported card table `snd_vt1724_juli_cards[]`.
- Integration role is purely declarative: it gives the board-specific source a stable ID and lets the generic driver include its card table in `card_tables[]`.

## `sources/bpf-next/sound/pci/ice1712/maya44.c`
- Board support for ESI Maya44 using two WM8776 codecs. It builds codec register caches, mixer controls, capture-source selection, GPIO-backed switches, and custom playback-routing semantics different from the generic VT1724 route control.
- Important symbols are `struct snd_wm8776`, `struct snd_maya44`, the `vol_info[]` table describing WM8776 register layouts, `wm8776_write_bits()`, GPIO helpers such as `maya_set_gpio_bits()`, and `set_rate()` which updates WM8776 master-mode clock ratio bits when the main driver changes sample rate.
- Integration is via `maya44_init()` setting `ice->hw_rates`, `ice->gpio.set_pro_rate`, `ice->force_rdma1 = 1`, and `ice->own_routing = 1`; control construction then hangs off `maya44_add_controls()`. The file relies on generic VT1724 GPIO helpers and standard ALSA kcontrol plumbing.
- Risks/study notes: register state is software-cached rather than read back, some control semantics are inverted by hardware wiring, only a subset of route outputs is exposed (`count = 4` with a FIXME for the rest), and rate support is narrower than the generic driver’s maximum. The control tables are the fastest way to understand user-visible behavior.

## `sources/bpf-next/sound/pci/ice1712/maya44.h`
- Header for Maya44 identifiers and exported card table.
- Key items are `MAYA44_DEVICE_DESC`, subvendor ID `VT1724_SUBDEVICE_MAYA44`, and `snd_vt1724_maya44_cards[]`.
- Integration role is static board identification for the generic VT1724 dispatcher.

## `sources/bpf-next/sound/pci/ice1712/phase.c`
- Combined board support for Terratec PHASE 22, PHASE 28, and TS22. Phase22 is mostly a thin AK4524 configuration layer; Phase28 adds a much larger custom WM8770 SPI implementation with cached mixer state, per-channel DAC controls, digital attenuation, deemphasis, and ADC oversampling.
- Important symbols are `akm_phase22` / `akm_phase22_priv` for Phase22 wiring, `struct phase28_spec`, the WM register definitions, `phase28_spi_write()`, `wm_get()` / `wm_put()`, and the control handlers for master/per-channel volume and mute. The `wm_vol[]` lookup table converts linear UI values into WM8770’s logarithmic attenuation model.
- Integration is through `phase22_init()` / `phase28_init()` plus corresponding `build_controls` hooks in `snd_vt1724_phase_cards[]`. Phase28 stores codec state in `ice->akm[0].images[]`, reusing the generic AKM image buffer as a convenient register cache even though the codec is a Wolfson part.
- Risks/study notes: there is a lot of manual GPIO bit-banging and cached state with no hardware readback, so suspend/resume or concurrent access bugs would be board-specific and subtle. Phase28 control code is the interesting part; Phase22 is mostly generic AKM configuration plus EEPROM data.

## `sources/bpf-next/sound/pci/ice1712/phase.h`
- Header for PHASE-family IDs and PHASE28 GPIO bit definitions.
- Important definitions are `VT1724_SUBDEVICE_PHASE22`, `VT1724_SUBDEVICE_PHASE28`, `VT1724_SUBDEVICE_TS22`, the exported `snd_vt1724_phase_cards[]`, and the `PHASE28_*` GPIO masks used by the SPI/AC97 helper code in `phase.c`.
- Integration role is both identification and hardware pin-map documentation for board-specific low-level code.

## `sources/bpf-next/sound/pci/ice1712/pontis.c`
- Board support for Pontis MS300 with WM8776 over I2C and CS8416 over GPIO-SPI. It provides DAC/ADC gain controls, ADC input selection, analog bypass, output swap, S/PDIF input-source selection, raw GPIO card controls, and procfs codec register dumps.
- Key symbols are `wm_get()` / `wm_put()`, SPI helpers for the CS8416 (`spi_write`, `spi_read`), mixer handlers such as `wm_dac_vol_*`, `wm_adc_mux_*`, `cs_source_*`, and the proc initializers `wm_proc_init()` / `cs_proc_init()`. `ice->gpio.saved[0]` is repurposed as software state for the active S/PDIF source.
- Integration is through `pontis_init()` setting `ice->vt1720`, codec counts, initial WM8776/CS8416 register programming, and the EEPROM override in `snd_vt1720_pontis_cards[]`. The file relies on the generic driver’s GPIO helper state (`write_mask`, `direction`) and I2C helper functions.
- Risks/study notes: procfs write access to WM registers is intentionally powerful, GPIO mask/direction controls mostly edit cached policy rather than immediately reprogramming hardware, and GPIO bits 4-7 are reserved for CS8416 signaling and must stay filtered. This file is a good example of a board using both I2C and custom SPI atop the generic VT1724 transport helpers.

## `sources/bpf-next/sound/pci/ice1712/pontis.h`
- Header for Pontis MS300 board identification.
- Important definitions are `PONTIS_DEVICE_DESC`, dummy subvendor ID `VT1720_SUBDEVICE_PONTIS_MS300`, and exported card table `snd_vt1720_pontis_cards[]`.
- Integration role is straightforward board registration metadata.

## `sources/bpf-next/sound/pci/ice1712/prodigy192.c`
- Board support for Audiotrak Prodigy 192 and optional MI/ODI/O S/PDIF add-on. It programs a STAC9460 codec via I2C, optionally discovers and drives an AK4114 receiver over a 4-wire GPIO protocol, exposes DAC/ADC and input-source controls, and updates codec clocking on sample-rate changes.
- Important symbols are `struct prodigy192_spec`, `stac9460_*` helpers and kcontrols, `stac9460_set_rate_val()` for safe rate-change muting, the 4-wire AK4114 transport (`write_data`, `read_data`, `prodigy192_4wire_start/finish`), and `prodigy192_miodio_exists()` which probes the add-on by register write/readback.
- Integration is through `prodigy192_init()` installing `ice->gpio.set_pro_rate`, optional `spec->ak4114`, and `prodigy192_add_controls()` which conditionally calls `snd_ak4114_build()` against the generic SPDIF capture PCM. EEPROM defaults also set GPIO directions/masks for the add-on wiring.
- Risks/study notes: STAC9460 ADC put handlers overwrite `change` per channel instead of aggregating it, so their return value reflects only the last lane touched; the add-on probe temporarily mutates an AK4114 register; and most codec state is read directly from hardware rather than maintained in a coherent shadow structure. The split between always-present STAC9460 logic and optional AK4114 logic is the main design boundary.

## `sources/bpf-next/sound/pci/ice1712/prodigy192.h`
- Header for Prodigy 192 IDs, codec address, and AK4114 GPIO wiring.
- Key items are `PRODIGY192_STAC9460_ADDR`, subvendor ID `VT1724_SUBDEVICE_PRODIGY192VE`, and the GPIO masks `VT1724_PRODIGY192_CS/CCLK/CDOUT/CDIN`.
- Integration role is hardware pin-map and board registration metadata for `prodigy192.c`.

## `sources/bpf-next/sound/pci/ice1712/prodigy_hifi.c`
- Multi-board support for Audiotrak Prodigy 7.1 HiFi, Prodigy HD2, and Hercules Fortissimo IV. The 7.1/Fortissimo path combines a WM8776 front/ADC codec over I2C with a WM8766 rear/center/side DAC over SPI; the HD2 path uses an AK4396 stereo DAC over a different SPI-like GPIO wiring.
- Important symbols are `struct prodigy_hifi_spec`, codec register helpers `wm_get()` / `wm_put()` / `wm8766_spi_write()` / `ak4396_write()`, shared master/per-channel volume logic (`wm_set_vol`, `wm8766_set_vol`), the large kcontrol tables, and PM resume helpers that reconstruct codec state after reset.
- Integration is through three separate `chip_init` / `build_controls` entries in `snd_vt1724_prodigy_hifi_cards[]`. The 7.1 path uses the generic driver’s `ice->akm` image buffer as a shadow register store for WM8776, while board init chooses DAC/ADC counts and PM callbacks.
- Risks/study notes: `wm_adc_mux_put()` returns `0` even when it changes hardware, which looks like a visible kcontrol bug; several helpers are duplicated or adapted from `pontis.c`; and the board family mixes three different control transports under one file, so keeping the HiFi and HD2 paths mentally separate is important. The EEPROM arrays and `chip_init` table show the intended board matrix clearly.

## `sources/bpf-next/sound/pci/ice1712/prodigy_hifi.h`
- Header for Prodigy HiFi/HD2/Fortissimo IV IDs and exported card table.
- Important definitions are the three subvendor IDs plus `snd_vt1724_prodigy_hifi_cards[]`; `PRODIGY_HIFI_DEVICE_DESC` is the descriptive module string for the family.
- Integration role is board identification only.

## `sources/bpf-next/sound/pci/ice1712/psc724.c`
- Board support for Philips PSC724 Ultimate Edge. Unlike several other files here, it leans on reusable helper modules `wm8766` and `wm8776` instead of hand-rolling every control, then layers board-specific GPIO mute/jack-detect behavior and user-facing control renaming on top.
- Important symbols are `struct psc724_spec`, low-level codec write callbacks `psc724_wm8766_write()` / `psc724_wm8776_write()`, GPIO-based master mute and headphone detection (`psc724_set_master_switch`, `psc724_set_jack_detection`, delayed work `hp_work`), and `psc724_set_pro_rate()` which restores codec volumes after rate-triggered PMCLK disruptions.
- Integration is through `psc724_init()` setting codec counts, initializing helper codecs, wiring `ice->gpio.set_pro_rate`, starting delayed jack polling, and using EEPROM override data because the real EEPROM is described as buggy. `psc724_add_controls()` renames helper-generated kcontrols to match board topology and adds two extra board switches.
- Risks/study notes: jack detection is polling-based (`JACK_INTERVAL` 1s), not interrupt-driven; mute behavior is coupled to headphone presence and codec powerdown state; and correctness depends on helper libraries maintaining their own shadow register state. This is the cleanest “helper-based” board in the subset and a good contrast with the hand-coded Wolfson/STAC implementations.

## `sources/bpf-next/sound/pci/ice1712/psc724.h`
- Header for PSC724 identification.
- Important definitions are `VT1724_SUBDEVICE_PSC724`, `PSC724_DEVICE_DESC`, and exported `snd_vt1724_psc724_cards[]`.
- Integration role is simple board metadata.

## `sources/bpf-next/sound/pci/ice1712/quartet.c`
- Board support for Infrasonic Quartet. It manages three layers of external logic: AK4113 over I2C for S/PDIF input, AK4620 codec chips over a GPIO SPI-like transport, and CPLD/external registers over GPIO for clocking, routing, mute, phantom power, and monitor paths.
- Important symbols are `struct qtet_spec` caching `scr`, `mcr`, and `cpld`; the GPIO bit definitions for external registers; clock conversion tables `qtet_rates[]` / `cks_vals[]`; register writers `set_scr()`, `set_mcr()`, `set_cpld()`; AK4620 rate handling in `qtet_akm_set_rate_val()`; and the custom clock-source API (`qtet_is_spdif_master`, `qtet_set_rate`, `qtet_set_spdif_clock`, `qtet_get_spdif_master_type`).
- Integration is deep: `qtet_init()` overrides the generic rate model, publishes three external clock names, reuses `ice->pro_open` and `ice->spdif.ops.open` to clamp runtime rate during external S/PDIF sync, builds AKM controls plus board-specific controls, and exposes a proc entry showing binary register snapshots.
- Risks/study notes: nearly every feature depends on carefully ordered GPIO toggling with fixed delays, so the cached register model in `qtet_spec` is critical; external clock behavior has three distinct modes (SPDIF, word clock 1xFS, word clock 256xFS); and hardware state changes are often multi-step to protect relays or phantom power sequencing. This file is the most custom clock/routing implementation in the set.

## `sources/bpf-next/sound/pci/ice1712/quartet.h`
- Header for Quartet IDs and exported card table.
- Important definitions are `QTET_DEVICE_DESC`, subvendor ID `VT1724_SUBDEVICE_QTET`, and `snd_vt1724_qtet_cards[]`.
- Integration role is board identification for the generic VT1724 probe path.
