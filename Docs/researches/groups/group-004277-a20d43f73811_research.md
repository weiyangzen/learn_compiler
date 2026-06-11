## `sources/bpf-next/sound/soc/codecs/cs35l56-shared.c`
- Purpose: shared CS35L56/CS35L63 support layer used by both ASoC and HDA-facing drivers. It centralizes regmap definitions, reset/hibernate flows, mailbox protocol, IRQ handling, DSP setup, calibration plumbing, speaker-ID GPIO helpers, and low-level hardware discovery.
- Important symbols/config: `cs35l56_set_asp_patch()` and `cs35l56_set_patch()` restore firmware-mutated registers; `cs35l56_regmap_*` / `cs35l63_regmap_*` encode bus endianness, register defaults, volatile/readable/precious rules, and `REGCACHE_MAPLE`; `cs35l56_fw_reg` tables abstract per-revision/per-device firmware register locations.
- Dependencies: heavy use of `regmap`, runtime PM, GPIO/regulator/SPI APIs, `cs_dsp`/`wmfw` firmware loader types, and `cs-amp-lib` for EFI calibration persistence and DSP coefficient helpers.
- Integration role: `cs35l56_hw_init()` identifies silicon, security state, OTP/firmware status, silicon UID, and default IRQ masks; runtime/system suspend-resume helpers preserve cache-only semantics around firmware hibernate/reset; `cs35l56_init_cs_dsp()` exposes Halo memory regions to higher-level DSP code in `cs35l56.c`.
- Risks: many sequences depend on strict ordering and bypassed regmap reads while cache-only is active; wrong `type`/`rev` selection changes firmware register addresses and reset sequences; SPI reset path assumes exclusive bus lock during reset; calibration path temporarily disables noise gates and depends on DSP control names/alg IDs matching firmware.
- Study notes: speaker-ID support has three tiers here: vendor/device property/GPIO in `cs35l56_get_speaker_id()`, on-chip GPIO validation/config/read helpers, and separate SoundWire XU parsing in `cs35l56.c`; exported symbols define the public “shared” ABI for transport-specific or higher-level codec drivers.

## `sources/bpf-next/sound/soc/codecs/cs35l56-spi.c`
- Purpose: SPI transport binding for the CS35L56 ASoC codec driver.
- Important symbols/config: `cs35l56_spi_probe()` allocates `struct cs35l56_private`, seeds `base.type = 0x56`, creates the SPI regmap via `cs35l56_regmap_spi`, marks `can_hibernate = true`, then runs `cs35l56_init_config_for_spi()`, `cs35l56_common_probe()`, `cs35l56_init()`, and optional IRQ registration.
- Dependencies: SPI core, shared regmap config from `cs35l56-shared.c`, and common/core probe/remove logic from `cs35l56.c`; PM hooks reuse `cs35l56_pm_ops_i2c_spi`.
- Integration role: thin bus wrapper that binds ACPI/`spi_device_id` matching to the generic codec core. It does not own audio/DSP logic.
- Risks: `base.type` is preset before hardware discovery, so probe depends on later `cs35l56_hw_init()` correcting/confirming identity; if `cs35l56_init()` succeeds but IRQ request fails, cleanup relies on `cs35l56_remove()`.
- Study notes: this file is intentionally small because the transport-specific complexity for SPI reset semantics lives in `cs35l56-shared.c`.

## `sources/bpf-next/sound/soc/codecs/cs35l56-test.c`
- Purpose: KUnit coverage for firmware naming/suffix selection and SoundWire on-chip speaker-ID property parsing for the CS35L56 driver.
- Important symbols/config: test fixtures use `struct cs35l56_test_priv` and parameterized `struct cs35l56_test_param`; `KUNIT_DEFINE_ACTION_WRAPPER` helpers clean up faux devices and software nodes; tests target `cs35l56_get_firmware_uid()`, `cs35l56_set_fw_name()`, `cs35l56_set_fw_suffix()`, and `cs35l56_process_xu_properties()`.
- Dependencies: `faux_device`, software-node APIs, EFI variable stubbing through `cs_amp_test_hooks->get_efi_variable`, and `kunit_activate_static_stub()` for on-chip speaker-ID helper interception.
- Integration role: validates policy logic rather than hardware I/O. It exercises fallback ordering among PCI SSID, firmware UID property, SoundWire link/UID suffixes, SSIDExV2 vendor qualifiers, and XU-based on-chip GPIO metadata.
- Risks: tests cover naming and XU parsing well, but do not exercise runtime PM error unwinding, DSP patching, mailbox/reset sequencing, or actual regmap interaction; duplicated test vectors in `cs35l56_test_onchip_spkid_cases` suggest intentional cross-suite reuse but also reduce uniqueness.
- Study notes: the SoundWire fixture models the ACPI/XU aliasing pattern by placing `"mipi-sdca-function-expansion-subproperties"` below `"AF01"`, which matches the production parsing assumptions in `cs35l56_process_xu_properties()`.

## `sources/bpf-next/sound/soc/codecs/cs35l56.c`
- Purpose: main ASoC codec implementation for CS35L56/CS35L63, layering ALSA controls, DAPM graph, DSP firmware lifecycle, calibration controls, PM, and probe/remove logic over the shared hardware helpers.
- Important symbols/config: user controls differ by silicon family (`cs35l56_controls` vs `cs35l63_controls`); DAI ops split into ASP (`cs35l56_ops`) and SoundWire (`cs35l56_sdw_dai_ops`); firmware naming is built by `cs35l56_get_firmware_uid()`, `cs35l56_set_fw_name()`, and `cs35l56_set_fw_suffix()`.
- Dependencies: ALSA SoC/DAPM/PCM APIs, `wm_adsp`/Halo DSP loader, shared low-level functions from `cs35l56-shared.c`, SoundWire APIs, ACPI firmware-property handling, and `cs-amp-lib` coefficient/calibration helpers.
- Integration role: `cs35l56_common_probe()` powers hardware, resolves speaker identity/firmware UID, parses SoundWire XU properties, initializes DSP scaffolding, and registers the component/DAIs; `cs35l56_init()` completes hardware init, soft-reset handling, cache sync, and mailbox hibernate prevention; `cs35l56_component_probe()` then binds ALSA-visible controls and queues DSP patch work.
- Risks: asynchronous `dsp_work` interacts with PM, reset, and component bias transitions; SoundWire patch flow disables IRQs and waits on `init_completion`, so re-enumeration timing is critical; `cs35l56_set_fw_name()` acquires runtime PM for on-chip speaker-ID reads and returns early on failures, which can block component probe; firmware suffix fallback logic mutates `fwf_suffix`/`fallback_fw_suffix` mid-load.
- Study notes: calibration is exposed in three surfaces here: debugfs wrappers, ALSA byte controls for restore blobs, and ALSA controls for ambient/factory calibration. The “Calibrate” DAPM input is a deliberate power island used to safely wake DSP paths before touching calibration coefficients.

## `sources/bpf-next/sound/soc/codecs/cs35l56.h`
- Purpose: private header for the CS35L56 ASoC driver core.
- Important symbols/config: `struct cs35l56_private` embeds `struct wm_adsp` first, then shared `struct cs35l56_base`, work items, SoundWire state, DAI/TDM state, completion, and calibration UI state; `cs35l56_private_from_base()` is the core container helper.
- Dependencies: shared public UAPI-like header `<sound/cs35l56.h>`, runtime PM, regulator/workqueue/completion infrastructure, and `wm_adsp.h`.
- Integration role: defines the cross-file private contract between transport bindings, shared helpers, main codec logic, and KUnit-visible functions.
- Risks: structure layout matters because the DSP object must be first member; many booleans encode state-machine edges (`soft_resetting`, `sdw_irq_no_unmask`, `sdw_attached`, `sysclk_set`) that must stay coherent across PM and async work.
- Study notes: only a small KUnit-visible API surface is exposed under `CONFIG_KUNIT`, which matches the tests’ focus on naming/XU parsing rather than the whole driver.

## `sources/bpf-next/sound/soc/codecs/cs40l50-codec.c`
- Purpose: ASoC codec front-end for the CS40L50 haptics device, focused on ASP playback configuration and PLL clock-source switching rather than full audio codec functionality.
- Important symbols/config: `struct cs40l50_codec` stores `daifmt`, `bclk_ratio`, and sample `rate`; `cs40l50_pll_cfg[]` maps supported external clock frequencies to PLL config IDs; DAPM supply `"ASP PLL"` triggers `cs40l50_clk_en()` to stop playback, start I2S, and switch refclk.
- Dependencies: MFD parent `struct cs40l50`, regmap, ASoC component/DAI APIs, and external DSP command helpers `cs40l50_dsp_write()` plus command IDs like `CS40L50_STOP_PLAYBACK`.
- Integration role: registered as a child platform codec component, using the parent device’s regmap. It configures serial audio ingress for haptic waveform playback.
- Risks: `cs40l50_swap_ext_clk()` depends on `bclk_ratio * rate` being in the small PLL table; unsupported clock or format combinations fail at runtime. `hw_params()` accumulates width bits into `codec->daifmt`, so repeated calls rely on `regmap_update_bits()` masking away stale width fields.
- Study notes: only I2S slave mode is supported here; no capture path, no DAPM power widgets beyond the PLL supply, and default BCLK ratio is hard-coded to 32 until the machine driver overrides it.

## `sources/bpf-next/sound/soc/codecs/cs4234.c`
- Purpose: full ASoC I2C codec driver for CS4234 with 5 DAC playback channels, 4 ADC capture channels, clock/rate constraint logic, VQ ramp sequencing, and runtime PM.
- Important symbols/config: large control surface covers group delay, noise gates, ramp timing, inversion, mute, low-latency path, and filter selection; `cs4234_dai_*` functions manage format, MCLK/LRCLK validation, rate constraints, and TDM slot mapping; `cs4234_powerup()` / `cs4234_shutdown()` implement reset, regulator, MCLK, and VQ ramp choreography.
- Dependencies: clocks, GPIOs, regulators, regmap, delayed work/completions, ALSA DAPM/DAI control APIs, and device-tree matching.
- Integration role: probe powers the part, validates device ID and analog supply voltage, seeds rate-divider constraints, then registers a single component/DAI. Runtime PM fully powers the device off and restores regcache on resume.
- Risks: several `regmap_update_bits()`/`regmap_read()` calls ignore return values in setters and probe configuration; `cs4234_dai_set_tdm_slot()` assumes contiguous TX slots and special-cases DAC5 masking; VQ ramp completion is time-based via delayed work rather than hardware status; `cs4234_dac14_grp_delay_put()` blocks changes if any ADC/DAC powerdown bit indicates active hardware.
- Study notes: rate support is constrained both by rational-divider tables and an extra rule that enforces datasheet-valid MCLK/rate windows, which is the main nontrivial ABI behavior machine drivers must satisfy.

## `sources/bpf-next/sound/soc/codecs/cs4234.h`
- Purpose: register map, bitfield definitions, timing constants, supported PCM format/rate masks, and small enums for CS4234.
- Important symbols/config: defines every codec register/bit used by `cs4234.c`, including serial port format, sample-width fields, DAC/ADC power and mute masks, interrupt masks, supply indices, and advisory base-rate enums.
- Dependencies: consumed entirely by `cs4234.c`; it assumes ASoC PCM format/rate macros are visible to translation units including it.
- Integration role: the driver’s hardware contract. It makes the main C file readable by naming otherwise dense 8-bit register fields.
- Risks: duplicated numeric masks/shifts for similarly named interrupt bits require careful use; any mismatch between these constants and hardware docs would silently corrupt power or TDM routing logic.
- Study notes: `CS4234_PCM_RATES` and `CS4234_FORMATS` are broader than any one machine configuration; actual runtime admissibility is narrowed in `cs4234_dai_startup()` and `cs4234_dai_hw_params()`.

## `sources/bpf-next/sound/soc/codecs/cs4265.c`
- Purpose: ALSA SoC driver for CS4265, exposing dual playback/capture DAIs, DAC/ADC controls, S/PDIF controls, and simple reset/regmap-based configuration.
- Important symbols/config: `clk_map_table[]` encodes valid `(mclk, rate)` combinations and FM/divider settings; `cs4265_set_sysclk()`, `cs4265_set_fmt()`, and `cs4265_pcm_hw_params()` translate machine-driver clocking and format choices into ADC/DAC/SPDIF register fields.
- Dependencies: I2C, regmap, GPIO reset, ALSA controls/DAPM, and device-tree matching.
- Integration role: straightforward codec registration after ID check and optional reset. Two DAIs share the same ops and DAPM graph; playback routes can also feed S/PDIF output and loopback.
- Risks: format handling is asymmetric: capture rejects right-justified mode while playback allows 16/24-bit RJ encodings; `cs4265_set_sysclk()` only validates MCLK against the table, not active sample rate until `hw_params()`; probe writes `CS4265_PWRCTL` directly after ID check, so defaults/regcache must agree with the intended power state.
- Study notes: no explicit PM hooks beyond reset on remove; power state is mostly handled through ASoC bias-level writes to `CS4265_PWRCTL`.

## `sources/bpf-next/sound/soc/codecs/cs4265.h`
- Purpose: private register/bit definitions for CS4265.
- Important symbols/config: defines chip ID/revision masks, power control bits, ADC/DAC/SPDIF format fields, control register addresses, and `CS4265_MAX_REGISTER`.
- Dependencies: consumed by `cs4265.c`.
- Integration role: centralizes the codec register ABI so the driver can use semantic names instead of raw literals.
- Risks: only a subset of fields have named masks; other controls in `cs4265.c` use raw bit positions directly, so this header is incomplete rather than exhaustive.
- Study notes: `CS4265_SPDIF_CTL2_DIF` and related format bits are important because the driver programs S/PDIF formatting in parallel with DAC formatting.

## `sources/bpf-next/sound/soc/codecs/cs4270.c`
- Purpose: older but full-featured ASoC I2C codec driver for CS4270, supporting playback/capture, master/slave mode, bias-based power management, and regulator-backed suspend/resume.
- Important symbols/config: `cs4270_mode_ratios[]` maps valid MCLK/LRCK ratios to speed/divider fields; `cs4270_set_dai_sysclk()` stores MCLK for later ratio lookup; `cs4270_hw_params()` programs speed/mode and I2S/LJ format; `cs4270_soc_put_mute()` preserves user mute state across stream mute callbacks.
- Dependencies: I2C, regulators, optional reset GPIO, regmap, ASoC controls/DAPM, and device tree.
- Integration role: machine drivers must call `set_sysclk()` so `hw_params()` can derive a valid ratio. Probe verifies chip ID and registers a single stereo DAI/component.
- Risks: runtime rate admissibility is effectively deferred until `hw_params()`; no DAPM power widgets beyond simple endpoints; suspend/resume assumes register cache is authoritative after full power loss and only waits 500ns after hard reset before I2C access.
- Study notes: comments explicitly describe limitations: software mode only, I2C only, and only I2S/left-justified formats. The `CONFIG_SND_SOC_CS4270_VD33_ERRATA` option removes divide-by-1.5 clock ratios from the table.

## `sources/bpf-next/sound/soc/codecs/cs4271-i2c.c`
- Purpose: I2C transport shim for the shared CS4271 codec core.
- Important symbols/config: copies `cs4271_regmap_config`, overrides `reg_bits = 8`, creates an I2C regmap, and passes it to `cs4271_probe()`.
- Dependencies: shared codec core in `cs4271.c` and the common header `cs4271.h`.
- Integration role: bus-specific minimal wrapper; all codec behavior lives in the shared core.
- Risks: none beyond regmap creation/probe failure; transport differences are intentionally isolated here.
- Study notes: this file shows the intended extension point: the core probe expects a ready-made regmap and device.

## `sources/bpf-next/sound/soc/codecs/cs4271-spi.c`
- Purpose: SPI transport shim for the shared CS4271 codec core.
- Important symbols/config: clones `cs4271_regmap_config`, overrides `reg_bits = 16`, `read_flag_mask = 0x21`, and `write_flag_mask = 0x20`, then delegates to `cs4271_probe()`.
- Dependencies: SPI core plus shared CS4271 codec core.
- Integration role: encapsulates SPI protocol framing differences while reusing the same codec implementation and DAI/component registration.
- Risks: SPI framing is entirely encoded in the local regmap overrides; any protocol mismatch would affect all accesses because the shared core never special-cases SPI.
- Study notes: there is no explicit `spi_device_id` table here; matching relies on driver name and OF data.

## `sources/bpf-next/sound/soc/codecs/cs4271.c`
- Purpose: shared ASoC codec implementation for CS4271, supporting I2C or SPI control ports, master/slave clocks, de-emphasis, reset GPIO, regulators, optional soft-reset workaround, and PM.
- Important symbols/config: `cs4271_clk_tab[]` enumerates valid `(master/slave, speed_mode, MCLK/rate)` combinations; `cs4271_set_dai_fmt()` programs DAC/ADC serial formats; `cs4271_hw_params()` optionally toggles soft reset, derives ratio/speed config, and reapplies deemphasis; `cs4271_component_probe()` powers up, syncs regcache, and enables control-port mode.
- Dependencies: regmap, optional `mclk`, reset GPIO, regulators, DT/platform data, and ASoC component/DAI APIs.
- Integration role: `cs4271_probe()` is the common entrypoint used by both I2C and SPI shims. The core owns register defaults, PM callbacks, controls, and DAPM endpoints.
- Risks: `cs4271_reset()` toggles GPIO without checking whether the optional reset GPIO exists; several flows assume `cs4271->reset` is usable. Clock/rate validity is enforced only at `hw_params()` time. The soft-reset workaround is intentionally undocumented hardware behavior per the inline comment.
- Study notes: de-emphasis is stateful and rate-dependent; `cs4271_set_deemph()` picks the closest supported deemphasis frequency rather than requiring an exact sample-rate match.

## `sources/bpf-next/sound/soc/codecs/cs4271.h`
- Purpose: tiny shared private header for CS4271 transport shims and core.
- Important symbols/config: exports `cs4271_dt_ids`, `cs4271_regmap_config`, and `cs4271_probe()`.
- Dependencies: regmap and OF helpers.
- Integration role: defines the narrow API between `cs4271.c` and the bus-specific `-i2c` / `-spi` wrappers.
- Risks: minimal; transport files depend on the exported regmap config being safe to copy-and-modify.
- Study notes: the intentionally small surface is a good cue that nearly all behavior belongs in the shared core.

## `sources/bpf-next/sound/soc/codecs/cs42l42-i2c.c`
- Purpose: I2C binding for the CS42L42 codec core.
- Important symbols/config: `cs42l42_i2c_probe()` allocates `struct cs42l42_private`, creates `cs42l42_regmap`, sets `devid`, `dev`, `irq`, and delegates to `cs42l42_common_probe()` plus `cs42l42_init()`; resume uses `cs42l42_resume()` then `cs42l42_resume_restore()`.
- Dependencies: common CS42L42 core symbols from `cs42l42.h`, I2C, regmap, ACPI/OF matching, and PM.
- Integration role: thin transport wrapper comparable to the CS4271/CS35L56 bus files; core functionality is external to this file.
- Risks: split resume path means state restore is two-phase and must stay ordered; if common probe succeeds and init fails, cleanup responsibility depends on the core functions.
- Study notes: the module imports the core namespace rather than reimplementing codec logic, reinforcing that this file is just transport/adaptor glue.
