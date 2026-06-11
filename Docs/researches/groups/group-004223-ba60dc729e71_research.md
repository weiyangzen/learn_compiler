## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_i2c.c`
Purpose: thin I2C transport binding for the shared CS35L41 HDA side-codec driver.

Important symbols/configuration:
- `cs35l41_hda_i2c_probe()` identifies supported ACPI/HID variants by substring-matching `dev_name()` against `CLSA0100`, `CLSA0101`, `CSC3551`.
- Successful probe delegates to `cs35l41_hda_probe(..., devm_regmap_init_i2c(...), I2C)`.
- `cs35l41_hda_i2c_remove()` delegates teardown to `cs35l41_hda_remove()`.
- `cs35l41_acpi_hda_match[]` and `cs35l41_hda_i2c_id[]` define discovery; PM is inherited from `cs35l41_hda_pm_ops`.

Dependencies/integration:
- Depends on shared definitions in `cs35l41_hda.h`, Linux I2C core, regmap, ACPI matching.
- Integration role is bus-specific adapter only; all policy and hardware init live in the common layer.

Risks/study notes:
- Device recognition relies on `dev_name()` string content rather than only ID tables; that is deliberate for serial-multi-instantiate cases but is brittle if naming conventions change.
- Probe returns `-ENODEV` for any unrecognized name even if ACPI matched the driver.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_property.c`
Purpose: platform-property override layer for CS35L41 HDA systems whose ACPI `_DSD` is missing, incomplete, or wrong.

Important symbols/configuration:
- `struct cs35l41_config` models per-subsystem overrides: amp count, boost type, channel map, GPIO indexes, and internal-boost electrical values.
- `cs35l41_config_table[]` is the core static quirk database keyed by subsystem ID strings; it overrides boost topology, GPIO layout, and speaker ordering for many OEM SKUs.
- `cs35l41_add_gpios()` synthesizes ACPI GPIO mappings (`reset-gpios`, `spk-id-gpios`, `cs-gpios`) via `devm_acpi_dev_add_driver_gpios()`.
- `generic_dsd_config()` is the main override path. It:
  - finds the matching quirk by `acpi_subsystem_id`,
  - optionally injects GPIO mappings when `_DSD` is absent,
  - derives per-amp `index` from SPI chip-select or I2C address,
  - fetches reset GPIO and speaker ID,
  - populates `cs35l41->hw_cfg` including boost type and GPIO functions.
- Special handlers:
  - `hp_i2c_int_2amp_dual_spkid()` handles HP dual-speaker-id systems without `_DSD`.
  - `lenovo_legion_no_acpi()` handles CLSA0100/0101 systems with no usable ACPI properties.
  - `missing_speaker_id_gpio2()` patches in a missing speaker-ID GPIO before calling `cs35l41_hda_parse_acpi()`.
- `cs35l41_prop_model_table[]` maps `(HID, SSID)` to one of those handlers.
- `cs35l41_add_dsd_properties()` is the exported dispatcher.

Dependencies/integration:
- Depends on `cs35l41_hda_property.h`, `cs35l41_hda.h`, ACPI GPIO mapping APIs, GPIO descriptor APIs, SPI APIs, and helper callbacks like `cs35l41_get_speaker_id()` and `cs35l41_hda_parse_acpi()`.
- Sits between low-level bus probe and shared hardware config parsing, effectively normalizing broken firmware descriptions into a usable `hw_cfg`.

Risks/study notes:
- Large static quirk tables are maintenance-heavy and easy to drift from real platform wiring.
- The `index` derivation rules differ between SPI, 2-amp I2C, and 3/4-amp I2C; that logic is central to correct left/right mapping.
- GPIO injection is intentionally skipped or partially skipped when `_DSD` already exists, so some broken-but-present ACPI descriptions can only be partially corrected.
- SPI CS handling is fragile: it only supports manual CS override for exactly 2 amps and depends on toggling one GPIO high to avoid bus contention.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_property.h`
Purpose: public interface for the CS35L41 property/quirk layer.

Important symbols/configuration:
- Declares `cs35l41_add_dsd_properties(struct cs35l41_hda *cs35l41, struct device *physdev, int id, const char *hid)`.

Dependencies/integration:
- Includes `linux/device.h` and `cs35l41_hda.h`.
- Used by shared CS35L41 HDA code to request firmware-property overrides.

Risks/study notes:
- Small header; the important point is the property layer is exposed as one entry point, so most behavior is intentionally hidden in the `.c` quirk table.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_spi.c`
Purpose: thin SPI transport binding for the shared CS35L41 HDA driver.

Important symbols/configuration:
- `cs35l41_hda_spi_probe()` accepts only devices whose `dev_name()` contains `CSC3551`.
- Delegates common init to `cs35l41_hda_probe(..., spi_get_chipselect(spi, 0), spi->irq, devm_regmap_init_spi(...), SPI)`.
- `cs35l41_acpi_hda_match[]` only exposes `CSC3551`; PM hooks come from `cs35l41_hda_pm_ops`.

Dependencies/integration:
- Depends on SPI core, regmap SPI backend, and shared `cs35l41_hda.h`.
- Mirrors the I2C file but passes SPI chip-select as the per-device identifier.

Risks/study notes:
- Same `dev_name()` string-matching fragility as the I2C binding.
- Only one HID is supported on SPI in the visible code.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.c`
Purpose: main CS35L56 HDA side-codec implementation: firmware loading, mixer/control creation, HDA component binding, playback hooks, runtime/system PM, ACPI parsing, and platform quirks.

Important symbols/configuration:
- `cs35l56_hda_dai_config[]` programs ASP1 format/slot routing and disables Windows-carried mixer state.
- Playback path:
  - `cs35l56_hda_play()` waits for DSP work, runtime-resumes, sends `CS35L56_MBOX_CMD_AUDIO_PLAY`, waits for PS0, enables ASP RX/TX bits.
  - `cs35l56_hda_pause()` clears playback, sends pause mailbox, disables ASP lanes, releases runtime PM.
  - `cs35l56_hda_playback_hook()` maps HDA PCM actions to play/pause, with special suspended-state handling.
- Runtime PM:
  - `cs35l56_hda_runtime_suspend()` stops DSP if booted, then calls shared suspend.
  - `cs35l56_hda_runtime_resume()` resumes shared state, restarts DSP if needed, otherwise forces hibernate state on failure.
- ALSA controls:
  - posture control via `posture_number`,
  - four ASP TX source enumerations driven by `cs35l56_tx_input_*`,
  - signed speaker playback volume with TLV dB scale.
  - `cs35l56_hda_create_controls()` dynamically prefixes controls with `amp_name`.
- Firmware workflow:
  - `cs35l56_hda_request_firmware_file()` normalizes filenames to lowercase with non-alnum replacement.
  - `cs35l56_hda_request_firmware_files()` implements fallback order across `(system, amp)` specific and generic `.wmfw`/`.bin`.
  - `cs35l56_hda_fw_load()` powers the DSP down/up, selects firmware based on preloaded ROM/runtime version, applies calibration, reinitializes audio, and logs tuning.
  - Firmware loading runs asynchronously in `dsp_work`.
- Debugfs calibration wrappers expose calibration operations while acquiring runtime PM.
- Component binding:
  - `cs35l56_hda_bind()` attaches the amp to a slot in `hda_component_parent`, installs playback hook, queues DSP work, creates controls/debugfs.
  - `cs35l56_hda_unbind()` cancels DSP work, removes controls/debugfs, powers DSP down if patched, clears component slot.
- System PM:
  - suspend disables shared IRQ before `no_irq`, pauses playback, and later asserts shared reset.
  - resume sequences re-disable IRQ during early phases, generate a spec-compliant reset pulse, runtime-resume, optionally reload firmware, and resume playback.
- Platform quirk:
  - `cs35l56_hda_fixup_yoga9()` repairs wrong `cirrus,dev-index` values for subsystem `17AA390B`.
- ACPI parsing:
  - `cs35l56_hda_read_acpi()` resolves ACPI companion even for serial-multi-instantiate, applies fixups, reads `cirrus,dev-index`, derives `system_name`, speaker ID suffix, and reset GPIO.
- Entry/exit:
  - `cs35l56_hda_common_probe()` performs reset, hw init, initial firmware boot, DSP halo init, DAI programming, runtime PM setup, and component registration.
  - `cs35l56_hda_remove()` unregisters component, tears down PM/DSP state, frees `system_name`, asserts reset.
  - Exports `cs35l56_hda_common_probe`, `cs35l56_hda_remove`, `cs35l56_hda_pm_ops`.

Dependencies/integration:
- Heavy dependence on shared Cirrus support libraries: `cs35l56_base`, DSP firmware APIs, amp calibration library, regmap, HDA component library, and generic HDA hooks.
- This is the core implementation used by both I2C and SPI transport wrappers.

Risks/study notes:
- Many control paths wait on `dsp_work`; async firmware load ordering matters for correct mixer/register access.
- `system_name` ownership is subtle: it may come from ACPI directly or from `kasprintf()` with a speaker-ID suffix; cleanup is manual.
- Control creation uses stack `name` buffers passed into `snd_ctl_new1()`, which is safe only if ALSA copies names internally.
- Firmware behavior differs depending on whether BIOS already patched firmware; study `firmware_missing` and `preloaded_fw_ver` branches carefully.
- IRQ sharing and reset sharing are first-class constraints; suspend/resume sequencing is designed around those races.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.h`
Purpose: shared CS35L56 HDA state definition and exported probe/remove interface.

Important symbols/configuration:
- `struct cs35l56_hda` aggregates:
  - `struct cs35l56_base base`,
  - HDA codec pointer,
  - async `dsp_work`,
  - topology identity (`index`, `num_amps`, `system_name`, `amp_name`),
  - `struct cs_dsp`,
  - playback/suspend flags,
  - per-amp ALSA controls,
  - optional debugfs root.
- `cs35l56_hda_from_base()` is the standard container helper.
- Declares `cs35l56_hda_pm_ops`, `cs35l56_hda_common_probe()`, `cs35l56_hda_remove()`.

Dependencies/integration:
- Pulls in Cirrus DSP/firmware headers, GPIO, workqueue, regulators, and `sound/cs35l56.h`.
- Shared by transport-specific files.

Risks/study notes:
- `system_name` is `const char *` but may point to allocated memory later freed in remove; lifetime is controlled by implementation, not the type.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_i2c.c`
Purpose: I2C binding for CS35L54/56/57 HDA devices.

Important symbols/configuration:
- `cs35l56_hda_i2c_probe()` allocates `struct cs35l56_hda`, initializes `base.dev`, optional hibernation support, creates I2C regmap, calls `cs35l56_hda_common_probe()`, then requests IRQ with `cs35l56_irq_request()`.
- Device IDs carry `driver_data` values `0x3554`, `0x3556`, `0x3557`, which the common probe uses as the HID/type.
- ACPI match table exposes `CSC3554/3556/3557`; PM delegates to `cs35l56_hda_pm_ops`.

Dependencies/integration:
- Thin wrapper over the common file plus shared IRQ setup in the CS35L56 library.

Risks/study notes:
- If IRQ request fails after common probe succeeds, the file manually calls `cs35l56_hda_remove()` to unwind.
- No extra platform logic here; all quirks live in the common implementation.

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_spi.c`
Purpose: SPI binding for CS35L54/56/57 HDA devices.

Important symbols/configuration:
- `cs35l56_hda_spi_probe()` allocates `struct cs35l56_hda`, runs `cs35l56_init_config_for_spi()`, optionally enables hibernation, creates SPI regmap, then calls `cs35l56_hda_common_probe(..., spi_get_chipselect(spi, 0))`.
- Post-probe IRQ setup mirrors the I2C binding.
- ID tables and ACPI match support `CSC3554/3556/3557`.

Dependencies/integration:
- Depends on SPI config helper `cs35l56_init_config_for_spi()` plus the shared common probe/remove logic.

Risks/study notes:
- Common probe uses chip-select as per-device `id`; correctness depends on ACPI `cirrus,dev-index` matching that numbering.
- Same unwind pattern as I2C if IRQ setup fails.

## `sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.c`
Purpose: reusable HDA side-codec component-binding library coordinating codec master and up to four child side-codec devices.

Important symbols/configuration:
- `hda_component_acpi_device_notify()` forwards ACPI notify events to bound components that advertised `acpi_notify`.
- `hda_component_manager_bind_acpi_notifications()` installs one ACPI notify handler if any component wants notifications.
- `hda_component_manager_unbind_acpi_notifications()` removes that handler.
- `hda_component_manager_playback_hook()` fans out playback lifecycle actions in three ordered phases: `pre_playback_hook`, `playback_hook`, `post_playback_hook`.
- `struct hda_scodec_match` plus `hda_comp_match_dev_name()` implement relaxed device-name matching based on bus prefix, HID, and index.
- `hda_component_manager_init()` creates `component_match` entries for all expected child slots and registers the master via `component_master_add_with_match()`.
- `hda_component_manager_bind()` zeroes component slots then calls `component_bind_all()`.
- `hda_component_manager_free()` unregisters the master.

Dependencies/integration:
- Depends on Linux component framework, ACPI, HDA codec core, and `hda_component.h`.
- Used by vendor side-codec drivers like CS35L56/TAS2781 to bind per-amp child devices into one HDA codec instance.

Risks/study notes:
- Matching is string-based on `dev_name()`, not solely on device identity objects; understanding expected naming patterns is essential.
- Playback hook ordering is explicit and may matter for coordinated multi-amp behavior.
- `parent->comps[0].adev` is assumed as the ACPI handle source for notify registration.

## `sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.h`
Purpose: public API and data structures for the HDA component-binding helper.

Important symbols/configuration:
- Limits: `HDA_MAX_COMPONENTS = 4`, `HDA_MAX_NAME_SIZE = 50`.
- `struct hda_component` stores bound device pointer, name, optional ACPI device and notification flags, and three playback hook stages plus ACPI notify callback.
- `struct hda_component_parent` holds the codec, a mutex, and the component slot array.
- Declares ACPI notification helpers, playback-hook fanout, init/bind/free helpers.
- Inline helpers:
  - `hda_component_from_index()` validates slot access.
  - `hda_component_manager_unbind()` wraps `component_unbind_all()` under the mutex.
- Provides no-op ACPI stubs when `CONFIG_ACPI` is disabled.

Dependencies/integration:
- Shared contract between HDA codec master drivers and side-codec component drivers.

Risks/study notes:
- Slot indexing is the central ABI between component parent and child drivers; many higher-level files compute amp index specifically to address this array.

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.c`
Purpose: shared TAS2781-family HDA support code: calibration extraction from EFI, generic HDA remove helper, and reusable ALSA kcontrol callbacks for profile/program/config selection.

Important symbols/configuration:
- `tasdev_fct_efi_guid[]` exposes vendor-specific EFI GUIDs for DELL/HP/LENOVO-style calibration storage.
- Calibration handling:
  - `cali_cnv()` reorders register fields and converts them to big-endian words.
  - `tas2781_apply_calib()` parses two on-disk/UEFI calibration formats:
    - V2/V3 format keyed by `tmp_val[0] == 2781`, with CRC32 verification and optional calibration-register-address node.
    - legacy V1 fixed-layout format with a different CRC window.
  - It rewrites calibration blobs into the device’s expected per-device format and optionally updates register addresses for `TASDEV_BASIC`.
  - `tas2781_save_calibration()` fetches EFI variables from one of two variable names and then calls `tas2781_apply_calib()`.
- `tas2781_hda_remove()` centralizes common HDA teardown: `component_del()`, PM disable, and `tasdevice_remove()`.
- Exported generic control callbacks:
  - profile info/get/set,
  - program info/get/put,
  - config info/get/put.
  These mostly clamp values, guard with `codec_lock`, and mutate fields in `tasdevice_priv`.

Dependencies/integration:
- Depends on EFI runtime services, CRC32, TAS device common structs (`tasdevice_priv`, `calidata`, `cali_reg`), HDA component ops, and ALSA control APIs.
- Shared by both I2C and SPI TAS2781 HDA bindings.

Risks/study notes:
- Calibration parsing mutates raw buffer contents in place and assumes specific EFI layouts; endian/offset handling is critical.
- On CRC failure the code zeroes `total_sz` and continues with default firmware behavior; that is a deliberate degraded mode.
- `catlog_id` selects vendor GUID; bindings must set it correctly before calling calibration load.

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.h`
Purpose: shared declarations/macros for TAS2781-family HDA code.

Important symbols/configuration:
- Defines `TASDEV_UEFI_CALI_REG_ADDR_FLG` and `TASDEV_CALIB_N`.
- Defines two ALSA control-constructor macros for `SNDRV_CTL_ELEM_IFACE_CARD` controls:
  - `ACARD_SINGLE_RANGE_EXT_TLV`
  - `ACARD_SINGLE_BOOL_EXT`
- `enum device_catlog_id` selects calibration GUID bucket.
- `struct tas2781_hda` stores `dev`, `priv`, three top-level kcontrol pointers, platform category, and binding-private state.
- Declares shared EFI GUID array and exported calibration/control helper functions.

Dependencies/integration:
- Included by both TAS I2C and SPI bindings.

Risks/study notes:
- The control-constructor macros embed temporary `struct soc_mixer_control` objects via compound literals; callers rely on ALSA using `private_value` as a stable pointer-sized payload.

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_i2c.c`
Purpose: I2C HDA binding for multiple TI speaker-amp variants (`TAS2781`, `TAS2770`, `TAS2563`, `TAS5825`) plus their HDA control/firmware integration.

Important symbols/configuration:
- Probe-time chip detection in `tas2781_hda_i2c_probe()` is based on `dev_name()` patterns, not only ACPI IDs. It assigns:
  - `device_name` HID,
  - `hda_chip_id`,
  - optional `chip_id`,
  - calibration saver function,
  - optional global I2C address.
- `tas2781_read_acpi()`:
  - finds the ACPI node by HID,
  - enumerates I2C serial-bus resources through `tas2781_get_i2c_res()` to discover per-device addresses,
  - reads subsystem ID,
  - for ASUS subsystem IDs, temporarily injects a `speakerid-gpios` mapping and reads a speaker-ID GPIO.
- Playback hook:
  - on `HDA_GEN_PCM_ACT_OPEN`, runtime-resumes, switches tuning on, marks `playback_started`.
  - on close, switches tuning off and autosuspends.
- Kcontrol callbacks:
  - `tas2781_amp_getvol/putvol()` delegate to shared TAS helpers under `codec_lock`.
  - `tas2781_force_fwload_get/put()` exposes a boolean firmware-force flag.
- Control tables vary by chip family: `tas2770_snd_controls`, `tas2781_snd_controls`, `tas5825_snd_controls`, plus generic profile/program/config controls.
- `tas2563_save_calibration()` is a separate EFI-variable reader for per-register EFI names (`R0_%d`, etc.), producing per-device big-endian calibration blobs.
- Firmware loading:
  - `tasdev_fw_ready()` parses RCA firmware, adds base controls, and for DSP-capable chips calls `tasdevice_dspfw_init()`.
  - `tasdevice_dspfw_init()` loads DSP firmware, adds program/config controls, initializes defaults, and applies calibration if available.
- Component binding:
  - `tas2781_hda_bind()` selects `catlog_id` from codec subsystem vendor, installs the component slot, and kicks `tascodec_init(..., tasdev_fw_ready)`.
  - `tas2781_hda_unbind()` removes controls and firmware state.
- PM:
  - runtime suspend stops tuning if playback is active,
  - runtime resume reloads current program,
  - system resume resets cached device state, reapplies program/config/init profile, and resumes tuning if needed.

Dependencies/integration:
- Depends on TI TAS firmware/common libraries (`tasdevice_*`, `tascodec_init`, parsers, reset, tuning), HDA component framework, EFI, ACPI, runtime PM, and several TLV headers.
- Bridges TI multi-amp devices into the generic HDA side-codec component framework.

Risks/study notes:
- Device detection is highly name-pattern driven and mixes `strstr()`/`strstarts()` checks; support depends on exact bus naming conventions.
- Control cleanup assumes only a small fixed control set; partial-control-add failures need careful reading.
- Firmware/calibration flow is asynchronous from component bind and varies significantly by chip family.
- `speaker_id` handling is only implemented for certain ASUS designs and older `INT8866` code paths explicitly tolerate missing subsystem IDs.

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_spi.c`
Purpose: SPI HDA binding for TAS2781 with SPI-specific register-access quirks, control setup, firmware loading, and PM behavior.

Important symbols/configuration:
- SPI-specific regmap:
  - `tasdevice_ranges[]` and `tasdevice_regmap` configure paged/windowed addressing.
  - `TAS2781_SPI_MAX_FREQ` limits bus speed to 4 MHz.
- SPI access quirks:
  - `tasdevice_spi_dev_read()` and `tasdevice_spi_dev_bulk_read()` handle the extra dummy byte required for non-book-0 or page>1 reads.
  - `tasdevice_spi_dev_update_bits()` reads with that same quirk before write-modify-write.
  - `tasdevice_spi_change_chn_book()` only supports changing the selected book for the current indexed device; other channels return `-EXDEV`.
- Reset path:
  - `tas2781_spi_reset()` uses shared reset GPIO if present, otherwise writes software reset.
- Firmware bootstrap:
  - `tascodec_spi_init()` builds `rca_binaryname`, initializes CRC8 table, stores codec pointer, and requests RCA firmware asynchronously.
  - `tasdev_fw_ready()` parses RCA firmware, adds controls, loads DSP binary named `TAS2XXX%04X-%01d.bin`, resets the amp before firmware download, loads program 0, and applies calibration.
- ACPI parsing:
  - `tas2781_read_acpi()` reads `ti,dev-index`, maps SPI chip-select to component index, and only grabs shared reset GPIO for index 0.
- ALSA controls:
  - SPI has custom get/put implementations using the SPI-aware register helpers for analog/digital volume and force-fwload.
  - Control names are built per speaker index in `tas2781_hda_spi_prf_ctl()`, `tas2781_hda_spi_snd_ctls()`, and `tas2781_hda_spi_dsp_ctls()`.
- Component binding mirrors the I2C model but uses `tascodec_spi_init()` and hard-codes `catlog_id = HP`.
- PM:
  - runtime suspend stops tuning and invalidates cached book/config.
  - system resume force-resumes PM, checks `TAS2781_REG_CLK_CONFIG`; if the chip looks reset, it reloads firmware/program state before resuming tuning.

Dependencies/integration:
- Depends on SPI core, custom regmap setup, TI TAS common firmware/load helpers, HDA component framework, runtime PM, and shared TAS2781 HDA helpers.

Risks/study notes:
- The SPI read dummy-byte rule is the key hardware-specific behavior; any register access path bypassing these helpers is suspect.
- `catlog_id` is fixed to `HP` here, so calibration GUID selection is simpler but more rigid than I2C.
- Control templates (`tas2781_snd_ctls`, `tas2781_prof_ctl`, `tas2781_dsp_ctls`) are mutable static objects whose `.name` fields are reassigned before instantiation; that is workable but shared-state heavy.
- Probe only accepts `TXNW2781` naming, so SPI support is narrower than I2C.
