## `sources/bpf-next/sound/soc/codecs/rt274.c`
RT274 ASoC codec driver over I2C/regmap for an HDA-verb-addressed Realtek part. The file owns codec bring-up, jack detect, DAPM graph, ALSA controls, DAI ops, PM resume/suspend, and bus registration.

Important symbols/configuration:
- `struct rt274_priv` stores regmap/component/jack state plus clocking fields `sys_clk`, `clk_id`, `fs`, `master`.
- `rt274_index_def` and `rt274_reg` are the driver’s cached/default register images; `rt274_index_sync()` restores indexed registers on resume.
- `rt274_volatile_register()` / `rt274_readable_register()` explicitly whitelist HDA verb-style registers and indexed regs for regmap.
- Audio format/clock path is handled by `rt274_hw_params()`, `rt274_set_dai_fmt()`, `rt274_set_dai_sysclk()`, `rt274_set_dai_pll()`, `rt274_set_bclk_ratio()`, `rt274_set_tdm_slot()`.

Dependencies and integration:
- Depends on ALSA SoC core, DAPM, regmap, I2C, PM, IRQ workqueues, and `rl6347a_hw_{read,write}` plus register/macros from `rt274.h`.
- Registers one DAI (`rt274-aif1`) and one `snd_soc_component_driver`.
- Probe validates `RT274_VENDOR_ID`, applies a long codec-init sequence, sets unsolicited jack detection, then registers IRQ and component.

Risks:
- Clock/rate coupling is strict: only 44.1/48 kHz families are accepted, and `sys_clk` must match the selected family.
- Several init writes use raw numeric registers (`0x6f`, `0x7a` etc.); maintenance requires datasheet context not present here.
- `rt274_set_bclk_ratio()` uses `(ratio / 50) == 0`, which only distinguishes ratios below 50 from others; that looks unusual versus exact-ratio checks.
- Jack detect is partly deferred by workqueue and partly IRQ-driven; ordering bugs would affect initial plug state.

Study notes:
- DAPM topology is simple: two ADC muxes, two DAC paths, HPO/LOUT muxes, and explicit pin-power supplies.
- Unlike RT286/RT298, combo-jack logic is minimal: direct HP/MIC sense bits without DMI-based policy.
- Resume path relies on indexed-register replay before `regcache_sync()`.

## `sources/bpf-next/sound/soc/codecs/rt274.h`
Register/verb definition header for RT274. It encodes HDA node IDs, HDA verb macros, indexed register offsets, bit masks, and public clock/DAI enums used by `rt274.c`.

Important symbols/configuration:
- `VERB_CMD(V, N, D)` builds 32-bit HDA-style register addresses.
- Node IDs such as `RT274_DAC_OUT0`, `RT274_MIC`, `RT274_HP_OUT`, `RT274_INLINE_CMD` define the logical widget map.
- Macros like `RT274_DAC_FORMAT`, `RT274_SET_PIN_HPO`, `RT274_GET_HP_SENSE`, `RT274_UNSOLICITED_MIC` centralize magic verb encodings.
- Indexed-register masks cover IRQ, I2S, MCLK/PLL2, mux selection, and clock source routing.

Dependencies and integration:
- Consumed directly by `rt274.c`; requires generic HDA verb constants from kernel audio headers.
- Serves as the ABI layer between driver logic and hardware verb/register encoding.

Risks:
- Heavy macro encoding means wrong node IDs or payload constants silently generate wrong register addresses.
- Some semantic names are narrow wrappers around literal values, so undocumented raw writes in `.c` still bypass this header.

Study notes:
- This codec exposes both HDA verb space and indexed vendor registers; understanding both is necessary to trace most writes.
- Enums distinguish system-clock source (`MCLK/PLL1/PLL2`) from PLL2 input source (`MCLK/BCLK`).

## `sources/bpf-next/sound/soc/codecs/rt286.c`
RT286/RT288 ASoC codec driver. It is structurally similar to RT274/RT298 but adds platform data, DMI quirks, combo-jack detection logic, and two AIFs.

Important symbols/configuration:
- `struct rt286_priv` includes `struct rt286_platform_data pdata`, allowing board-specific combo-jack and GPIO behavior.
- `rt286_jack_detect()` is the key behavior block: in combo-jack mode it powers HV/VREF/LDO1, biases MIC1, runs CBJ detection phases via `RT286_CBJ_CTRL1/2`, and tears power down when unplugged.
- `force_combo_jack_table` and `dmi_dell` enable behavior quirks for specific boards/vendor IDs.
- DAPM graph includes explicit supplies (`HV`, `VREF`, `LDO1`, `LDO2`, `MCLK MODE`), REC mixers, Front/Surround paths, and speaker/headphone outputs.

Dependencies and integration:
- Depends on `sound/rt286.h` platform-data definitions in addition to local `rt286.h` and `rl6347a.h`.
- Registers two DAIs (`rt286-aif1`, `rt286-aif2`), supports ACPI IDs for RT286 and Intel alias `INT343A`, and handles both RT286 and RT288 vendor IDs.
- Probe restores all indexed and verb defaults manually, applies combo-jack/GPIO quirks, then registers threaded IRQ and component.

Risks:
- Combo-jack detection is timing-sensitive with `msleep(50/300)` and multiple control writes; suspend/resume or IRQ races could mis-detect headsets.
- DMI-driven behavior changes hardware programming for only some systems, so platform misidentification would materially change jack behavior.
- Clocking is still limited to 44.1/48 kHz families and a narrow sysclk table.

Study notes:
- `is_mclk_mode()` is used as a DAPM route condition, making power topology depend on current clock-source selection.
- `rt286_support_power_controls[]` centralizes the widgets put into D1 during probe; that table is a useful summary of powered nodes.

## `sources/bpf-next/sound/soc/codecs/rt286.h`
RT286 hardware definition header. It maps codec widgets, verb-register addresses, indexed register offsets, bit fields, and AIF/clock enums for the RT286/RT288 driver.

Important symbols/configuration:
- Widget IDs cover DAC/ADC, mixer widgets, speaker, MIC1, line/beep, and HP output.
- Macros define core verb targets such as mux selection, amp gain, pin widget control, GPIO programming, and stream format.
- Indexed-register names such as `RT286_CBJ_CTRL1/2`, `RT286_IRQ_CTRL`, `RT286_PLL_CTRL1`, `RT286_DEPOP_CTRL*` reveal the main control domains.
- `RT286_SCLK_S_MCLK` vs `RT286_SCLK_S_PLL` and `RT286_AIF1/AIF2` are the main public enums.

Dependencies and integration:
- Used by `rt286.c`; complements external `sound/rt286.h` platform-data types.
- Encodes nearly all symbolic hardware access except a few raw constants still present in the driver.

Risks:
- Bitfield definitions are dense and similar to RT298; confusing the two headers would be easy during maintenance.
- `VERB_CMD` composition means these values are not plain register offsets; debugging requires remembering that distinction.

Study notes:
- ADC source values are sparse (`BEEP=4`, `LINE1=5`, `I2S=6`, `MIC1=7`), which explains why the driver uses `SOC_VALUE_ENUM_SINGLE_DECL` instead of a plain sequential enum.

## `sources/bpf-next/sound/soc/codecs/rt298.c`
RT298 codec driver, again HDA-verb/regmap based, with combo-jack support and two AIFs. Relative to RT286 it adds unsolicited-response programming, more supply rails, ADC post-power filter-reset logic, and headset-state caching.

Important symbols/configuration:
- `struct rt298_priv` extends the common shape with `pdata` and `is_hp_in`, used to suppress repeated combo-jack processing when HP state is unchanged.
- `rt298_jack_detect()` mirrors RT286 but additionally returns `-1` when combo-jack state has not changed.
- `rt298_adc_event()` unmutes ADC input amps on power-up and conditionally resets digital filters if MCLK is absent by checking `RT298_VAD_CTRL`.
- Probe sets unsolicited inline/HP/MIC notifications and `RT298_IRQ_FLAG_CTRL`, then initializes `is_hp_in = -1`.

Dependencies and integration:
- Depends on platform data from `sound/rt298.h`, local register definitions in `rt298.h`, and `rl6347a` regmap transport helpers.
- Registers two DAIs and one component with DAPM supplies for `HV`, `VREF`, `BG_MBIAS`, `LDO1/2`, `VREF1`, `LV`, etc.
- ACPI probing can inject platform data via `acpi_match_device(...)->driver_data`, though this prompt only shows consumption, not the actual data payload definitions.

Risks:
- The state-suppression path in `rt298_jack_detect()` changes semantics: callers must treat negative return as “no update” rather than pure error.
- Several raw register writes/updates (`0x04`, `0x1b`, etc.) are not named in the header, which obscures intent.
- Clocking constraints remain narrow; unsupported sysclks or rates fail hard.

Study notes:
- Compared with RT286, the power graph is richer and microphone path power-down depends on `!*mic` while LDO1 power-down depends on `!*hp`.
- `rt298_set_bias_level()` contains an explicit analog startup sequence with temporary DC-gain and register `0x52` changes.

## `sources/bpf-next/sound/soc/codecs/rt298.h`
RT298 register/bitfield header. It is the symbolic contract for the RT298 driver: node IDs, verb encodings, indexed registers, IRQ/filter/VAD-related registers, and clock enums.

Important symbols/configuration:
- Adds RT298-specific nodes such as `RT298_DIG_CVT` and unsolicited controls for `INLINE_CMD`, `HP_OUT`, and `MIC1`.
- Indexed-register definitions include `RT298_D_FILTER_CTRL`, `RT298_WIND_FILTER_CTRL`, `RT298_VAD_CTRL`, and `RT298_IRQ_FLAG_CTRL`, which back the driver’s extra filter-reset and IRQ setup logic.
- ADC select values match the RT286 sparse mapping.
- Clock selection is binary here: `RT298_SCLK_S_MCLK` or `RT298_SCLK_S_PLL`.

Dependencies and integration:
- Used almost entirely by `rt298.c`.
- Also depends on generic HDA verb constants from kernel audio headers.

Risks:
- Similarity to RT286 header invites copy/paste mistakes; the extra RT298-specific fields matter for ADC event and unsolicited handling.
- Some hardware behavior still relies on unnamed literal register offsets in the `.c` file, so this header is not a complete map.

Study notes:
- The presence of `INLINE_CMD` unsolicited support suggests firmware/inline event reporting beyond simple HP/MIC pin sense.
- `RT298_IRQ_FLAG_CTRL` is notable because RT286 does not expose that symbol in its local header.

## `sources/bpf-next/sound/soc/codecs/rt5514-spi.c`
SPI-side helper/PCM driver for RT5514 DSP capture. This is not the main codec control driver; it exposes a DSP memory buffer as a capture PCM and exports SPI burst read/write helpers for firmware and buffer access.

Important symbols/configuration:
- Global `rt5514_spi` stores the single SPI device instance; helper APIs use it implicitly.
- `struct rt5514_dsp` tracks DSP circular-buffer addresses, consumer offset, delayed copy work, and active PCM substream.
- `rt5514_spi_copy_work()` polls DSP write pointer, copies one ALSA period at a time from DSP SRAM via `rt5514_spi_burst_read()`, handles wraparound, updates `dma_offset`, and calls `snd_pcm_period_elapsed()`.
- `rt5514_spi_burst_read()` / `rt5514_spi_burst_write()` implement the device’s odd burst protocol and byte-order reversal in 8-byte blocks.

Dependencies and integration:
- Registers a standalone component/DAI named `rt5514-dsp-cpu-dai` for capture-only DSP audio at 16 kHz mono.
- Used by `rt5514.c` when DSP firmware loading or calibration needs SPI access.
- Depends on `rt5514-spi.h` for address constants and SPI command IDs.

Risks:
- `rt5514_spi` is global, so multiple instances are not supported safely.
- `rt5514_spi_burst_read()` returns `int` but semantically uses boolean success/failure; callers treat nonzero as success.
- Delayed-work polling every 5 jiffies plus IRQ-triggered scheduling can create subtle timing/load issues.
- The driver assumes transfer lengths are multiples of 8; no enforcement except comments and loop structure.

Study notes:
- The DSP ring buffer layout is device-driven via readable base/limit/wp registers rather than fixed constants.
- This file is more “transport + PCM shim” than codec control.

## `sources/bpf-next/sound/soc/codecs/rt5514-spi.h`
Header for RT5514 SPI transport helpers and DSP buffer constants.

Important symbols/configuration:
- `RT5514_SPI_BUF_LEN` fixes burst chunking at 240 bytes.
- Defines DSP SRAM/IRQ-mapped addresses: `RT5514_BUFFER_VOICE_BASE`, `...LIMIT`, `...WP`, `RT5514_IRQ_CTRL`.
- `RT5514_IRQ_STATUS_BIT` is the pending-data bit used by the SPI PCM shim.
- Exposes `rt5514_spi_burst_read()` and `rt5514_spi_burst_write()`.

Dependencies and integration:
- Used by both `rt5514-spi.c` and, conditionally, `rt5514.c`.
- When `CONFIG_SND_SOC_RT5514_SPI` is off, callers in `rt5514.c` are compiled out by preprocessor guards rather than stubbed here.

Risks:
- Comments say burst lengths “must be a multiple of 8”, but the prototypes cannot enforce it.
- Address constants are raw DSP-mapped addresses, not regmap logical offsets.

Study notes:
- This file is the key bridge between control-plane I2C code and data/firmware-plane SPI code for RT5514.

## `sources/bpf-next/sound/soc/codecs/rt5514.c`
Main RT5514 codec driver over I2C with optional DSP/SPi integration. It handles analog capture routing, clock/PLL/TDM programming, DSP firmware enable/disable control, and regmap indirection through a DSP-mapped I2C window.

Important symbols/configuration:
- Dual regmaps: `i2c_regmap` talks 32-bit DSP-mapped absolute addresses; `regmap` exposes a 16-bit logical register space implemented by `rt5514_i2c_read/write()`.
- `rt5514_i2c_patch` and `rt5514_patch` are startup patches for DSP/I2C bridge state and logical codec defaults.
- `rt5514_dsp_voice_wake_up_put()` is the largest behavior block: optionally calibrates PLL3 with a provided clock, enables DSP prep, loads two firmware blobs over SPI, starts the DSP, and restores normal mode when disabled.
- Audio path centers on capture only: DMIC/AMIC inputs, two stereo ADC mixer chains, optional ASRC, and a single capture DAI.

Dependencies and integration:
- Depends on `rl6231` for clock and PLL calculations, on firmware loader APIs, and conditionally on `rt5514-spi.h` for DSP firmware/calibration reads.
- Consumes platform data / device properties such as `realtek,dmic-init-delay-ms`, `realtek,dsp-calib-clk-name`, and `realtek,dsp-calib-clk-rate`.
- Probe validates device ID with a retry to tolerate line glitches, applies patches, and registers one AIF capture DAI.

Risks:
- DSP enable path assumes SPI support and firmware availability; missing SPI support only logs errors in some paths and leaves feature behavior limited.
- Firmware lengths are rounded to 8-byte multiples via `((fw->size/8)+1)*8`, which may over-read caller intent unless firmware buffers are padded-safe.
- Global power/bias sequencing interacts with DSP state; `set_bias_level()` forcibly disables DSP when leaving `BIAS_OFF`.
- Many raw absolute-address writes in DSP prep/calibration have no symbolic wrappers.

Study notes:
- `rt5514_calc_dmic_clk()` is a small but important derived-clock helper: it selects the highest divider keeping DMIC clock within roughly 1 to 3.072 MHz.
- `rt5514_i2s_use_asrc()` uses a simple heuristic `sysclk > lrck * 384` to decide ASRC power routing.

## `sources/bpf-next/sound/soc/codecs/rt5514.h`
RT5514 register and bitfield header plus driver private-state definition.

Important symbols/configuration:
- Defines the logical register map (`0x2000`-`0x2ff4`), DSP mapping base `0x18000000`, firmware filenames, and PLL/sysclk source enums.
- Bitfields cover analog power rails, I2S/TDM formatting, DMIC source selection, PLL source, ADC clocks, ASRC enables, ADC mix controls, mic-boost gain, and PLL coefficient packing.
- `struct rt5514_priv` captures platform data, both regmaps, clock handles, clock/PLL state, DSP enable flag, and cached PLL3 calibration value.

Dependencies and integration:
- Used by `rt5514.c`; also includes public platform-data declarations from `<sound/rt5514.h>`.
- Works with `rl6231` helpers for PLL calculation and clock-divider selection.

Risks:
- This header mixes logical codec registers with DSP absolute mapping conventions; callers must know which regmap is in use.
- `RT5514_PLL_N_MASK` and related packing macros require care because `*_SFT` naming is not fully symmetric with raw max/mask definitions.

Study notes:
- The private struct reveals the driver is capture-focused and DSP-aware rather than a full playback/capture codec implementation.
- Firmware filenames are hardcoded here, so userspace firmware layout is part of the functional contract.

## `sources/bpf-next/sound/soc/codecs/rt5575-spi.c`
SPI firmware-loader helper for ALC5575/RT5575. Unlike RT5514 SPI support, this file does not expose a PCM interface; it only creates/fetches an SPI device from DT and writes firmware blobs into DSP memory.

Important symbols/configuration:
- `rt5575_spi_get_device()` resolves a `spi-parent` phandle plus optional chip-select index, finds the controller, and instantiates a child `spi_device` dynamically with modalias `rt5575`.
- `rt5575_spi_burst_write()` formats burst writes using a packed buffer struct with little-endian address and fixed 240-byte payload space.
- `rt5575_spi_fw_load()` loads four firmware files and writes them to fixed DSP addresses `0x5f400000`, `0x5f600000`, `0x5f7fe000`, `0x5f7ff000`.

Dependencies and integration:
- Used by `rt5575.c` when the chip reports SPI-boot mode.
- Depends on firmware loader, OF phandles, SPI core, and definitions from `rt5575-spi.h`.

Risks:
- `rt5575_spi_burst_write()` always sends `sizeof(buf)` regardless of `end`, so each transaction includes stale/padded bytes beyond the live payload.
- `spi_new_device()` creates a device but this file never frees it; lifetime is delegated elsewhere and not shown here.
- No readback/verification of written firmware is performed.

Study notes:
- The driver assumes firmware segmentation and target addresses are fixed by hardware/ROM boot expectations.
- This is a transport helper, not a standalone Linux driver module.

## `sources/bpf-next/sound/soc/codecs/rt5575-spi.h`
Conditional interface header for RT5575 SPI firmware loading.

Important symbols/configuration:
- Exposes `rt5575_spi_get_device()` and `rt5575_spi_fw_load()` when `CONFIG_SND_SOC_RT5575_SPI` is enabled.
- Provides inline fallback stubs returning `NULL` / `-EINVAL` otherwise.

Dependencies and integration:
- Included by `rt5575.c`.
- Encodes the build-time optional dependency on the SPI loader without forcing all users to link it.

Risks:
- Stubbed `-EINVAL`/`NULL` behavior means callers must still emit user-facing diagnostics; `rt5575.c` does so.
- The header does not expose transfer constants or protocol details; those remain internal to `rt5575-spi.c`.

Study notes:
- This pattern makes the I2C codec driver compile cleanly across kernels/configs with or without SPI support.

## `sources/bpf-next/sound/soc/codecs/rt5575.c`
Main RT5575/ALC5575 I2C codec/component driver. It is much thinner than older Realtek codecs: it mainly validates identity, optionally boots DSP firmware via SPI, exposes volume/switch controls, and registers four generic DAIs.

Important symbols/configuration:
- `rt5575_readable_register()` whitelists a small set of DSP/control/status registers, including boot mode, IDs, volume controls, DSP boot status, and efuse registers.
- `rt5575_get_priv_id()` reads a 64-bit private ID by programming `RT5575_EFUSE_PID` and reading two efuse data words.
- `rt5575_fw_load_by_spi()` switches DSP bus state, calls `rt5575_spi_fw_load()`, releases reset/interrupts, toggles `RT5575_SW_INT`, and polls until firmware run completion.

Dependencies and integration:
- Uses two regmaps: `dsp_regmap` is raw 32-bit DSP-mapped I2C, and `regmap` is a logical 16-bit register view implemented through DSP mapping via `rt5575_i2c_read/write()`.
- Integrates with `rt5575-spi.h` only when boot mode indicates `RT5575_BOOT_SPI`.
- Registers four wide DAIs (`aif1`-`aif4`), each allowing up to 8 channels and up to 192 kHz, but no custom DAI ops are implemented in this file.

Risks:
- `regmap_read_poll_timeout(..., ret, !ret, ...)` reuses `ret` as both status variable and polled register value; it works only if `RT5575_SW_INT` is expected to clear to zero, but the naming is confusing.
- Firmware load failure paths collapse to `-ENODEV`, losing some error specificity.
- DAPM is intentionally trivial (`INPUT` to all capture AIFs, all playback AIFs to `OUTPUT`), so real routing likely lives in DSP/firmware rather than Linux-visible widgets.

Study notes:
- This driver is firmware-centric: successful probe may require SPI even though the control bus is I2C.
- The private-ID log in probe is one of the few board-identifying diagnostics exposed here.

## `sources/bpf-next/sound/soc/codecs/rt5575.h`
RT5575 local register definitions and driver private state.

Important symbols/configuration:
- Defines logical register addresses for boot/id, per-path volume controls, DSP bus/boot state, efuse data, and DSP mapping base `0x18000000`.
- Boot-mode constants `RT5575_BOOT_MASK` / `RT5575_BOOT_SPI` control whether the I2C driver must load firmware by SPI.
- `enum` defines four AIF IDs.
- `struct rt5575_priv` stores the owning I2C client, component pointer, and two regmaps.

Dependencies and integration:
- Consumed by `rt5575.c`; SPI helper interface is separate in `rt5575-spi.h`.
- The simple private struct reflects the minimal runtime state in the driver.

Risks:
- Register coverage in this header is intentionally sparse; many functional DSP details are opaque to Linux.
- Because logical accesses are remapped through DSP space, these addresses are not direct bus offsets in practice.

Study notes:
- The register set suggests a DSP-driven smart amplifier/processing device rather than a classic analog-heavy codec.

## `sources/bpf-next/sound/soc/codecs/rt5616.c`
RT5616 classic analog codec driver over I2C/regmap, with private-register windowing, full DAPM graph for mic/boost/ADC/DAC/headphone/lineout paths, PLL/MCLK handling, and explicit depop/charge-pump sequences.

Important symbols/configuration:
- Uses regmap range config `rt5616_ranges[]` to expose private indexed registers via `RT5616_PRIV_INDEX/PRIV_DATA`; this is the main structural difference from the HDA-verb codecs above.
- `init_list` is a private-register patch applied after reset/power-up.
- `struct rt5616_priv` tracks regmap, optional MCLK, sysclk/pll state, per-AIF LRCK/BCLK, and master/slave mode.
- Event handlers `rt5616_charge_pump_event()`, `rt5616_hp_event()`, `rt5616_lout_event()`, `rt5616_bst1_event()`, `rt5616_bst2_event()`, `rt5616_adc_event()` implement analog power/depop/mute sequencing.

Dependencies and integration:
- Depends on `rl6231` for PLL and clock-divider calculations and on `rt5616.h` for extensive register definitions not shown here.
- Registers one full-duplex stereo DAI (`rt5616-aif1`), one component, and rich DAPM routes tying analog pins to digital interface.
- Probe validates `RT5616_DEVICE_ID == 0x6281`, resets, powers VREF/MB/BG/FV rails, applies the init patch, then registers the component.

Risks:
- Analog event sequencing is delicate and delay-heavy (`msleep`, `mdelay`); regressions could cause pops or unstable biasing.
- Shutdown explicitly forces HP/LOUT volume registers to `0xc8c8`; this indicates hardware requires safe mute state on system shutdown.
- PLL source selection collapses `RT5616_PLL1_S_BCLK1` and `...BCLK2` to the same `RT5616_PLL1_SRC_BCLK1` programming in visible code.

Study notes:
- This file is the most analog-centric of the set; DAPM routes directly mirror signal flow through boost amps, record mixers, DAC mixers, HPO/LOUT mixers, and charge pump.
- `set_bias_level()` follows the standard ASoC pattern of enabling MCLK on transitions toward `ON` and disabling it when leaving `ON`, while also managing analog bias rails from `OFF` to `STANDBY`.
