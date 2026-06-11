## `sources/bpf-next/sound/pci/oxygen/Makefile`
Build wiring for the Oxygen family ALSA PCI drivers. It groups common core objects into `snd-oxygen-lib`, generic/reference-card support into `snd-oxygen`, the SE6X variant into `snd-se6x`, and Asus/Xonar support into `snd-virtuoso`, all gated by `CONFIG_SND_*` Kconfig symbols. Integration note: `snd-oxygen-lib` is the shared substrate used by the card-specific modules; study module boundaries here before tracing runtime behavior.

## `sources/bpf-next/sound/pci/oxygen/ak4396.h`
Register/bit definitions for the AK4396 DAC control interface. Important symbols are control register indices (`AK4396_CONTROL_*`, `AK4396_*_ATT`) and format/rate/mute bits like `AK4396_DIF_*`, `AK4396_DFS_*`, `AK4396_SMUTE`, `AK4396_SLOW`. It is pure hardware ABI description used by `oxygen.c`; main risk is silent misprogramming if format/rate bits are combined incorrectly.

## `sources/bpf-next/sound/pci/oxygen/cm9780.h`
Definitions for the CM9780 AC'97 companion codec/jack/mixer/GPIO registers. Key areas are jack routing (`CM9780_JACK` and `*_2MIC/*_2LI` paths), mixer fanout/SPDIF bits, and GPIO setup/status bits used to switch analog capture paths. Integration is through AC'97 accesses in `oxygen_lib.c` and mixer policy in `oxygen_mixer.c`; study this header when untangling line/mic/front-panel routing behavior.

## `sources/bpf-next/sound/pci/oxygen/cs2000.h`
Register map and bitfields for the CS2000 clock generator/PLL used on some Xonar boards. Important symbols define device config, ratio registers, freeze/update sequencing, clock source/divider selection, and bandwidth/locking options. Integration is concentrated in `xonar_pcm179x.c`; risk is high because incorrect PLL/rate programming can break all downstream audio clocks.

## `sources/bpf-next/sound/pci/oxygen/cs4245.h`
Register definitions for the CS4245 codec used by Xonar DG/DGX. It covers DAC/ADC mode selection, MCLK ratios, signal routing, PGA gains, interrupt status, and the SPI framing constants (`CS4245_SPI_*`). This header underpins the shadow-register SPI logic in `xonar_dg.c` and user controls in `xonar_dg_mixer.c`; study the `*_FM_*`, `*_DIF_*`, and input select fields first.

## `sources/bpf-next/sound/pci/oxygen/cs4362a.h`
Bitfield definitions for the multichannel CS4362A DAC. Important groups are power/config, serial format, ramp/mute/de-emphasis, channel inversion, sample-rate family, and per-channel volume/mute layout. It is consumed by `xonar_cs43xx.c`; risk is register-bank positional complexity because later channel blocks mirror earlier ones.

## `sources/bpf-next/sound/pci/oxygen/cs4398.h`
Register/bit definitions for the stereo CS4398 DAC. Notable symbols are part/revision IDs, sample-rate family, de-emphasis, serial data format, routing/inversion, mute policy, volume registers, and filter/ramp control. Integration is in `xonar_cs43xx.c`; paired with CS4362A it forms the Xonar D1/DX output stack.

## `sources/bpf-next/sound/pci/oxygen/oxygen.c`
Card-driver front end for the generic/reference CMI8788/8787 family plus a few board variants. It matches PCI subsystem IDs to model enums, initializes board-specific DAC/ADC chips via SPI/GPIO, exposes ALSA controls like DAC rolloff and digital-source selection, and fills `struct oxygen_model` overrides on top of `model_generic`. Dependencies are the shared core (`oxygen.h`, `oxygen_lib.c`, `oxygen_pcm.c`, `oxygen_mixer.c`), board codec headers, and `model_xonar_dg` for DG/DGX delegation; main risks are model-specific GPIO sequencing, resume paths that only reinitialize some components, and implicit assumptions that per-board cached register state is authoritative.

## `sources/bpf-next/sound/pci/oxygen/oxygen.h`
Core public interface for the Oxygen helper library and card drivers. It defines PCM channel indices, device-config flags, `OXYGEN_PCI_SUBID` helpers, the extensible `struct oxygen_model` callback table, the main `struct oxygen` runtime state, and function prototypes for I/O, PCM, mixer, probe, and persistence helpers. This file is the architectural center: every card model plugs behavior into `oxygen_model`, so study callback lifetimes and lock-bearing fields (`reg_lock`, `mutex`, `interrupt_mask`, `streams`) early.

## `sources/bpf-next/sound/pci/oxygen/oxygen_io.c`
Low-level MMIO/PIO and peripheral helper layer. It wraps raw register reads/writes, maintains `saved_registers`, implements fragile AC'97 read/write retries with completion waits, SPI/I2C writes, UART reset/write, and EEPROM access. Integration is broad across the whole driver stack; the main risks are hardware-timing sensitivity, AC'97 unreliability explicitly documented in comments, and side effects from helper functions that both touch hardware and mutate saved shadow state.

## `sources/bpf-next/sound/pci/oxygen/oxygen_lib.c`
Shared driver core: probe, initialization, interrupt handling, proc dump, suspend/resume, EEPROM recovery, PCIe bridge quirks, and teardown. Important symbols/functions are `oxygen_interrupt`, `oxygen_init`, `oxygen_search_pci_id`, `oxygen_restore_eeprom`, `oxygen_pci_probe`, and the suspend/resume restore bitmaps. It integrates the card-specific `oxygen_model` hooks with ALSA card registration and shared runtime state; key risks are interrupt-mask races, reliance on saved-register replay during resume, and model init occurring before IRQ request but after hardware programming.

## `sources/bpf-next/sound/pci/oxygen/oxygen_mixer.c`
Shared ALSA mixer/control implementation for DAC volume/mute, stereo upmixing, SPDIF controls, monitor paths, and AC'97 source/volume switches. Important logic includes `oxygen_update_dac_routing`, `oxygen_update_spdif_source`, control-template filtering in `add_controls`, and policy interactions that auto-mute conflicting AC'97 capture sources. Dependencies are ALSA control APIs, `cm9780.h`, and card-model callbacks; study lock usage carefully because some controls hold `mutex` while calling model hooks or AC'97 I/O.

## `sources/bpf-next/sound/pci/oxygen/oxygen_pcm.c`
Shared ALSA PCM engine for all Oxygen-family devices. It declares hardware capability templates, maps ALSA substreams to chip DMA channels, programs DMA/count/routing/format registers in `*_hw_params`, manages interrupt enabling in `prepare`, and starts/stops grouped streams in `trigger`. Integration depends on `oxygen_model` for rate-specific DAC/ADC programming and on `oxygen_regs.h` for channel/register mapping; risks are format/rate coupling across shared I2S blocks and model-specific capture path distinctions such as SPDIF-vs-I2S or AC'97-vs-I2S reuse of channel B/C.

## `sources/bpf-next/sound/pci/oxygen/oxygen_regs.h`
Full hardware register and bitfield map for the Oxygen/CMI878x chips. It describes DMA engines, interrupt control, function mode, I2S/SPDIF, EEPROM, 2-wire, SPI, GPIO/GPI, monitor routing, AC'97 control, and revision/test registers. This is the binary hardware ABI for the whole subsystem; studying register groups here is prerequisite for understanding all higher-level files.

## `sources/bpf-next/sound/pci/oxygen/pcm1796.h`
Register/bit definitions for PCM1796/PCM1792A-family DACs. Important areas are attenuation registers, mute/de-emphasis/format bits, filter/oversampling options, mono/channel selection, and ID/status fields. Used heavily in `xonar_pcm179x.c`; risk is that some boards reuse the same logic over SPI and I2C, so register semantics stay constant while transport changes.

## `sources/bpf-next/sound/pci/oxygen/se6x.c`
Minimal card driver for the Studio Evolution SE6X. It provides a compact `oxygen_model` with no DAC volume/mute controls, simple GPIO setup, placeholder DAC/ADC param hooks, and a routing adjustment that duplicates stereo to two DAC outputs. Integration is almost entirely via shared Oxygen core; study note: the sparse implementation implies board-specific control is likely offloaded to an external microcontroller or fixed hardware behavior.

## `sources/bpf-next/sound/pci/oxygen/virtuoso.c`
PCI front-end for Asus Xonar/Virtuoso cards. Its main role is subsystem-ID matching and delegating model selection to `get_xonar_pcm179x_model`, `get_xonar_cs43xx_model`, or `get_xonar_wm87x6_model`, then handing off probe to `oxygen_pci_probe`. Integration risk is mostly around ID coverage and broken-EEPROM fallback via `OXYGEN_PCI_SUBID_BROKEN_EEPROM`.

## `sources/bpf-next/sound/pci/oxygen/wm8766.h`
Register/bitfield definitions for the WM8766 DAC. It covers per-channel attenuation, mute/powerdown, input format/word length, de-emphasis and rate fields, and mute-pin behavior. No implementation is visible here, so treat it as hardware ABI support for another Xonar model path outside this subset.

## `sources/bpf-next/sound/pci/oxygen/wm8776.h`
Register and bit definitions for the WM8776 codec, copied from the ASoC driver naming scheme. It includes headphone/DAC/ADC volumes, routing/mux, digital interface formats, master clock ratios, powerdown, ALC/limiter/noise-gate, and output mux control. Integration is not shown in this prompt, so this file mainly anchors register semantics for other model drivers.

## `sources/bpf-next/sound/pci/oxygen/wm8785.h`
Compact register/bit definitions for the WM8785 ADC. Key symbols are master/slave clock ratios, oversampling rate, serial format/word length, LR/bclk polarity, and per-channel high-pass/powerdown bits. `oxygen.c` uses these definitions to manage the generic/reference-card ADC path and expose the ADC filter control.

## `sources/bpf-next/sound/pci/oxygen/xonar.h`
Shared Xonar-facing interface layer on top of the Oxygen core. It defines small per-board data structs (`xonar_generic`, `xonar_hdmi`) and prototypes for output power, external-power monitoring, CS53x1 rate programming, GPIO-based control helpers, HDMI handling, and model-selection entry points. This header is the contract that keeps the many Xonar subdrivers loosely aligned.

## `sources/bpf-next/sound/pci/oxygen/xonar_cs43xx.c`
Model driver for Xonar D1/DX-class boards using CS4398 + CS4362A DACs and CS5361 ADC. It implements I2C shadow-register programming, board init/cleanup/resume, DAC rate-family updates, volume/mute/filter controls, front-panel switching, and an `oxygen_model` describing routing and AC'97 interaction. Dependencies include `xonar_lib.c`, `cm9780.h`, codec headers, and shared mixer/PCM core; main risks are split state across two DAC types and GPIO/AC'97 coordination for input routing.

## `sources/bpf-next/sound/pci/oxygen/xonar_dg.c`
Hardware-control half of the Xonar DG/DGX driver. It manages CS4245 over SPI with full shadow-save/load, initializes GPIO output routing and delayed speaker enable, updates DAC/ADC sample-rate family and MCLK fields, remaps DAC routing for the DG jack topology, and exports suspend/resume helpers. Integration is completed by `xonar_dg_mixer.c`; risks are long anti-pop delays, reliance on shadow coherency, and unusual playback rerouting that also changes mute bits.

## `sources/bpf-next/sound/pci/oxygen/xonar_dg.h`
Public definitions for the DG/DGX subdriver. It contains GPIO masks, capture/output enum values, the CS4245 shadow-operation enum, and `struct dg` holding codec shadow registers plus user-selected routing/volume state. This header is the data contract between `xonar_dg.c`, `xonar_dg_mixer.c`, and `oxygen.c` when `model_xonar_dg` is selected.

## `sources/bpf-next/sound/pci/oxygen/xonar_dg_mixer.c`
Mixer/control layer for Xonar DG/DGX. It defines ALSA controls for analog output mode, headphone volume/mute, per-source capture gains, capture source selection, and ADC HPF freeze; applies these by mutating the `dg` shadow state and writing CS4245/GPIO state. Integration depends on `xonar_dg.c` helpers and shared Oxygen routing; study note: several controls change both codec registers and global playback routing, so user-visible mixer operations have nonlocal effects.

## `sources/bpf-next/sound/pci/oxygen/xonar_hdmi.c`
UART protocol helper for HDMI-equipped Xonar models. It formats command packets with checksums, initializes the HDMI controller, updates HDMI audio parameters from ALSA hw_params, narrows PCM hardware rates for HDMI-capable multichannel playback, and parses simple `"OK"` acknowledgements from UART input. This integrates through `xonar_pcm179x.c` model hooks; risk is protocol opacity because most command meanings are hard-coded and only lightly documented.

## `sources/bpf-next/sound/pci/oxygen/xonar_lib.c`
Shared helper implementation for multiple Xonar models. It handles delayed output enable/disable, external-power loss detection through GPIO/GPI interrupt hooks, CS53x1 ADC clock-mode GPIO programming, and a generic GPIO-backed ALSA switch helper. Integration role is support glue for `xonar_cs43xx.c` and `xonar_pcm179x.c`; the clearest behavioral risk is that power-loss detection only logs and leaves a `TODO` for stopping active PCMs.

## `sources/bpf-next/sound/pci/oxygen/xonar_pcm179x.c`
Largest Xonar model driver, covering PCM1796/PCM1792A-based boards such as D2/D2X, HDAV1.3, ST/STX/STX II, and Xense, with optional CS2000 clocking and HDMI support. It abstracts DAC transport over SPI/I2C, maintains shadow registers for PCM1796 and CS2000, detects daughterboards, programs board-specific GPIO/topology, manages headphone gain offsets and output selection, exposes extra ALSA controls, and fills several `oxygen_model` variants selected by subsystem ID. Dependencies are extensive (`xonar.h`, `xonar_lib.c`, `xonar_hdmi.c`, `cm9780.h`, `pcm1796.h`, `cs2000.h`); major risks are board-matrix complexity, stateful per-model branching, and special cases like broken I2C or H6 daughterboard paths that disable normal mixer semantics.
