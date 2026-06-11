## `sources/bpf-next/drivers/hwmon/pmbus/mp2975.c`
- Purpose: PMBus hwmon/regulator driver for MPS multi-phase VR controllers `mp2971`, `mp2973`, and `mp2975`, with substantial vendor-register translation for per-rail/per-phase telemetry and limits.
- Important symbols/config: `struct mp2975_data` caches runtime-discovered scaling (`vref`, `vout_max`, `curr_sense_gain`, phase counts); `mp2975_info`/`mp2973_info` define PMBus formats and callbacks; `mp2975_ddinfo[]` maps chip variants; optional regulator exposure is gated by `CONFIG_SENSORS_MP2975_REGULATOR`.
- Dependencies/integration: Relies heavily on `pmbus_read_*`, `pmbus_do_probe()`, PMBus page switching, and virtual phase support (`PMBUS_PHASE_VIRTUAL`). Probe dynamically identifies rail count, phase layout, VID mode, VOUT format, current-sense gain, and voltage scaling before handing the populated `pmbus_driver_info` to the core.
- Risks/study notes: Several paths intentionally override standard PMBus semantics (`VOUT_MODE`, OVP/UVP, phase current reads). Device state is mutated during probe (`PMBUS_PAGE`, VOUT format registers), so this driver assumes exclusive control. `mp2975_data2reg_linear11()` keeps a `negative` flag that is never set, so only non-negative conversions are effectively supported here.

## `sources/bpf-next/drivers/hwmon/pmbus/mp2993.c`
- Purpose: PMBus driver for MPS `MP2993`, mainly translating nonstandard scaling and limit encodings into PMBus-friendly values.
- Important symbols/config: Scaling constants (`MP2993_VOUT_OVUV_*`, `MP2993_VIN_*`), `mp2993_linear11_exponent_transfer()` for forced-exponent writes, `mp2993_identify()` forcing both rails to `PB_VOUT_MODE_DIRECT`, and `mp2993_info` with two-page capability masks.
- Dependencies/integration: Uses PMBus core read/write callbacks to reinterpret VOUT/VIN limits, temperature limits, and current-limit registers while leaving many standard reads unsupported (`-ENODATA`) so the core can fall back or omit attributes.
- Risks/study notes: Probe mutates device VOUT mode on both pages. Temperature limits are hardwired to page 0 semantics. The isolated `//` line in `mp2993_write_word_data()` is harmless C but visually suspicious and worth checking in blame/history.

## `sources/bpf-next/drivers/hwmon/pmbus/mp5023.c`
- Purpose: Minimal PMBus hwmon driver for MPS `MP5023` hot-swap controller.
- Important symbols/config: Single static `mp5023_info` with direct-format coefficients for VIN/VOUT/IOUT/POWER/TEMP and a narrow `func[0]` mask.
- Dependencies/integration: No custom callbacks; probe is just `pmbus_do_probe(client, &mp5023_info)`. Device-tree matching uses `"mps,mp5023"`.
- Risks/study notes: This is purely table-driven; any device quirks beyond fixed direct coefficients are not handled here.

## `sources/bpf-next/drivers/hwmon/pmbus/mp5920.c`
- Purpose: PMBus driver for `MP5920`-compatible hot-swap chips with model-string validation.
- Important symbols/config: `mp5920_info` encodes direct-mode coefficients; probe reads `PMBUS_MFR_MODEL` and accepts only exact `"MP5920"` length/content.
- Dependencies/integration: Requires SMBus word-read support and uses `pmbus_do_probe()` after validating identity. Error handling is via `dev_err_probe()`.
- Risks/study notes: Model check is strict (`ret == 6` and exact bytes), so compatible chips with variant strings are rejected unless explicitly added.

## `sources/bpf-next/drivers/hwmon/pmbus/mp5926.c`
- Purpose: PMBus driver for `MP5926` with runtime selection between direct mode and a chip-specific linear11 VOUT encoding.
- Important symbols/config: `struct mp5926_data` stores effective `vout_mode` and extracted linear exponent; probe checks `EFUSE_CFG` bit 12 and `I_SCALE_SEL` bit 6; callbacks override `PMBUS_VOUT_MODE` and `PMBUS_READ_VOUT`.
- Dependencies/integration: Builds on PMBus core format conversion, but intercepts VOUT reads because the chip uses linear11 mantissa packing where the core expects linear16 semantics for VOUT.
- Risks/study notes: In linear mode, the driver rewrites all sensor-class formats to `linear`, not just VOUT. Study the bit assignments carefully: the workaround is about matching the core’s format assumptions, not just exposing raw register contents.

## `sources/bpf-next/drivers/hwmon/pmbus/mp5990.c`
- Purpose: Shared PMBus driver for MPS `MP5990` and `MP5998` hot-swap controllers.
- Important symbols/config: Variant-specific `mp5990_info` vs `mp5998_info`; `struct mp5990_data` caches direct-vs-linear VOUT mode and exponent from `MP5990_EFUSE_CFG`; callbacks patch `VOUT_MODE` and linear11 `READ_VOUT`.
- Dependencies/integration: Probe selects variant from OF or I2C ID, clones the matching `pmbus_driver_info`, inspects efuse config, possibly flips several sensor classes to `linear`, then calls `pmbus_do_probe()`.
- Risks/study notes: Like `mp5926`, this depends on faking VOUT mode so the PMBus core interprets VOUT correctly. Error messages use plain `dev_err()` without newline discipline or `dev_err_probe()`.

## `sources/bpf-next/drivers/hwmon/pmbus/mp9941.c`
- Purpose: PMBus driver for `MP9941`, including chip setup for VOUT direct mode, VID resolution discovery, and input-current scaling.
- Important symbols/config: Vendor registers `MFR_ICC_MAX`, `MFR_RESO_SET`, `MFR_VR_MULTI_CONFIG_R1`; `struct mp9941_data` stores `vid_resolution`; `mp9941_identify()` programs iin scale, reads VID step, then forces VOUT direct format.
- Dependencies/integration: Uses `identify` callback so device configuration is applied during PMBus core init. Custom read/write callbacks rescale VIN, IIN, and VID-based VOUT min/max/UV registers.
- Risks/study notes: Probe/identify writes persistent configuration registers, not just cached state. Limit registers mix direct mV presentation with raw VID-step storage, so read/write asymmetry is intentional and important.

## `sources/bpf-next/drivers/hwmon/pmbus/mp9945.c`
- Purpose: PMBus driver for `MP9945` single-phase VR controller with three possible VOUT encodings: VID, direct, or linear16-like fixed scaling.
- Important symbols/config: `enum mp9945_vout_mode`, `struct mp9945_data` (`vid_resolution`, `vid_offset`), `mp9945_read_vout()` conversion logic, and `mp9945_identify()` which reads `PMBUS_VOUT_MODE` plus page-3 vendor config registers.
- Dependencies/integration: Overrides `PMBUS_VOUT_MODE` to always report direct so the core does not mis-handle nonstandard VOUT encodings; probe explicitly sets page 0 before `pmbus_do_probe()`.
- Risks/study notes: Page management is central: identification temporarily switches to page 3, then restores page 0. VOUT UV warn and OV/UV fault limits use different raw encodings from `READ_VOUT`, so each path has separate conversion logic.

## `sources/bpf-next/drivers/hwmon/pmbus/mpq7932.c`
- Purpose: PMBus/regulator driver for `MPQ7932` PMIC and single-page `MPQ2286`, focused on byte-only VOUT access.
- Important symbols/config: `struct mpq7932_data` carries both `pmbus_driver_info` and `pmbus_platform_data`; optional regulator descriptors vary between 6-page and 1-page devices; `PMBUS_VOUT_COMMAND` is forced through byte transactions.
- Dependencies/integration: Probe derives page count from OF match data, fills per-page `func[]`, marks `PMBUS_NO_CAPABILITY`, and delegates to the PMBus core. Custom callbacks fake `MFR_VOUT_MIN/MAX` and redirect `READ_VOUT`/`VOUT_COMMAND`.
- Risks/study notes: The fake min/max values exist only to satisfy PMBus regulator helpers. Because word access to `VOUT_COMMAND` fails at the hardware layer, any future path bypassing these callbacks will break voltage control.

## `sources/bpf-next/drivers/hwmon/pmbus/mpq8785.c`
- Purpose: PMBus driver shared by `MPM3695`, `MPM3695-25`, `MPM82504`, and `MPQ8785`, with optional DT-driven feedback-divider programming.
- Important symbols/config: `enum chips`, per-chip `voltage_scale_loop_max_val[]`, `mpq8785_identify()` for runtime VOUT-mode discovery, `mpm82504_read_word_data()` for signed temperature fixup.
- Dependencies/integration: Probe clones a base `pmbus_driver_info`, chooses chip-specific VOUT format handling, optionally writes `PMBUS_VOUT_SCALE_LOOP` from `mps,vout-fb-divider-ratio-permille`, then uses `pmbus_do_probe()`.
- Risks/study notes: `mpq8785_read_byte_data()` deliberately rewrites VID-reported `VOUT_MODE` to direct to keep PMBus core identification happy. The DT property directly alters hardware scaling and is range-checked against chip-specific masks only.

## `sources/bpf-next/drivers/hwmon/pmbus/pim4328.c`
- Purpose: PMBus driver for Flex PIM/BMR modules `pim4006`, `pim4328`, and `pim4820`, with model autodetection and custom status synthesis.
- Important symbols/config: `struct pim4328_data` stores the detected chip ID; `pim4328_read_word_data()` maps phase-specific VIN/IIN vendor registers; `pim4328_read_byte_data()` augments `STATUS_BYTE` using additional vendor status registers.
- Dependencies/integration: Probe validates `PMBUS_MFR_MODEL`, allocates both driver info and platform data, sets PMBus flags (`PMBUS_NO_CAPABILITY`, `PMBUS_NO_WRITE_PROTECT`, sometimes `PMBUS_USE_COEFFICIENTS_CMD`), and configures virtual phases where appropriate.
- Risks/study notes: `phase` is used as a selector between input A/B sensors rather than normal per-phase output current semantics. Supported functionality differs sharply by detected model, so mismatched device strings matter.

## `sources/bpf-next/drivers/hwmon/pmbus/pli1209bc.c`
- Purpose: PMBus driver for Vicor `PLI1209BC` digital supervisor with two pages but only page 1 exposed as meaningful telemetry/regulator output.
- Important symbols/config: Static platform data disables capability probing (`PMBUS_NO_CAPABILITY`); `pli1209bc_read_word_data()` rescales `READ_POUT` and returns zero for invalid off-state VOUT/TEMP reads; optional regulator exposes only `vout2`.
- Dependencies/integration: Probe only sets `client->dev.platform_data` then calls `pmbus_do_probe()`. Core conversion handles the rest via direct coefficients and page layout.
- Risks/study notes: Page 0 is intentionally omitted from `func[]` because it is aggregate/redundant. Returning zero instead of an error for off-state invalid readings is a policy choice that may hide device/offline distinction.

## `sources/bpf-next/drivers/hwmon/pmbus/pm6764tr.c`
- Purpose: Small PMBus driver for ST `PM6764TR`, mainly exposing a nonstandard voltage monitor register through PMBus virtual VMON support.
- Important symbols/config: `PM6764TR_PMBUS_READ_VOUT` vendor register `0xD4`; callback maps `PMBUS_VIRT_READ_VMON` to that register; `pm6764tr_info` declares VOUT format as `vid` and enables `PMBUS_HAVE_VMON`.
- Dependencies/integration: Depends on PMBus core virtual-register plumbing to surface `inX`/`vmon` sysfs attributes. No probe-time device programming.
- Risks/study notes: Only one custom read path exists; everything else is standard PMBus core behavior. If the vendor register’s units differ from normal VMON expectations, that translation is not handled here.

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus.c`
- Purpose: Generic fallback PMBus driver that discovers capabilities dynamically for devices without dedicated chip drivers.
- Important symbols/config: `struct pmbus_device_info` carries preset page count and flags; `pmbus_identify()` infers page count, VOUT format, and supported sensor groups; the `pmbus_id[]` table encodes per-device flags like `PMBUS_SKIP_STATUS_CHECK`.
- Dependencies/integration: Works entirely through PMBus core helper probes (`pmbus_check_*`, `pmbus_clear_faults`, `pmbus_do_probe`). It intentionally aborts on direct-mode VOUT because generic coefficient handling is not implemented here.
- Risks/study notes: The direct-mode rejection is explicit and important; generic support is intentionally conservative. Dynamic page probing repeatedly writes `PMBUS_PAGE`, so devices with unusual paging side effects may still need dedicated drivers.

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus.h`
- Purpose: Shared PMBus internal header defining register enums, status bits, sensor classes, formats, driver info ABI, and helper prototypes/macros used by all PMBus drivers in this directory.
- Important symbols/config: `enum pmbus_regs`, `enum pmbus_data_format`, `enum vrm_version`, functionality bitmasks (`PMBUS_HAVE_*`), virtual register range (`PMBUS_VIRT_*`), and `struct pmbus_driver_info` callback contract.
- Dependencies/integration: This is the core interface between chip-specific drivers and `pmbus_core.c`. Regulator descriptor macros (`PMBUS_REGULATOR*`) encode common regulator integration patterns.
- Risks/study notes: Callback semantics matter: `-ENODATA` means “fall back to standard PMBus access,” while other negative errors suppress fallback. Many chip drivers in this set depend on that distinction.

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus_core.c`
- Purpose: Main PMBus framework implementation: page/phase management, SMBus access wrappers, format conversion, sysfs/hwmon attribute creation, optional regulator integration, IRQ fault handling, and debugfs support.
- Important symbols/config: `struct pmbus_data` is the runtime hub; `_pmbus_read_*`/`_pmbus_write_*` wrap chip callbacks plus fallback logic; conversion helpers (`pmbus_reg2data_*`, `pmbus_data2reg_*`) implement direct/linear/VID/IEEE754 transforms; `pmbus_do_probe()` orchestrates init, capability discovery, hwmon registration, regulator registration, IRQ setup, and debugfs.
- Dependencies/integration: Every chip driver ultimately feeds a `pmbus_driver_info` here. The core depends on PMBus callback contracts from `pmbus.h`, Linux hwmon/regulator/thermal/debugfs subsystems, and SMBus page/phase access discipline.
- Risks/study notes: This file defines many implicit behavioral contracts that chip drivers exploit, especially fallback-on-`-ENODATA`, VOUT linear16 assumptions, and per-page status clearing. Sensor attribute exposure is dynamic and can trigger real device reads/writes during probing and alarm handling.

## `sources/bpf-next/drivers/hwmon/pmbus/pxe1610.c`
- Purpose: PMBus driver for Infineon `PXE1610`, `PXE1110`, and `PXM1310`, with page-0 boot fixup and VID-mode identification.
- Important symbols/config: `PXE1610_NUM_PAGES = 3`; `pxe1610_identify()` reads `PMBUS_VOUT_MODE` per page and maps low 5 bits to `vr12` or `vr13`, shrinking `info->pages` if later pages are absent.
- Dependencies/integration: Probe requires byte/word/block SMBus support, forcibly switches the device to page 0 before reading `PMBUS_MFR_ID`, clones `pxe1610_info`, then calls `pmbus_do_probe()`.
- Risks/study notes: Page-0 write before probing is mandatory because the device may not power up there. Identification logic treats unknown later pages as truncation, but page 0 failure is fatal.

## `sources/bpf-next/drivers/hwmon/pmbus/q54sj108a2.c`
- Purpose: PMBus driver for Delta quarter-brick modules plus a sizable device-specific debugfs control surface.
- Important symbols/config: `q54sj108a2_info[]` is small; most complexity lives in `struct q54sj108a2_data`, `q54sj108a2_debugfs_read()`, and `q54sj108a2_debugfs_write()` for operation control, write-protect state, blackbox/history access, and flash-key-assisted default-store commands.
- Dependencies/integration: Probe validates manufacturer ID/model/revision, runs `pmbus_do_probe()`, then adds a subdirectory under the PMBus core debugfs directory via `pmbus_get_debugfs_dir()`.
- Risks/study notes: Debugfs writes actively unlock write protection and invoke persistent device actions (`STORE_DEFAULT_ALL`, blackbox erase). This is far more invasive than normal hwmon exposure and should be treated as privileged service tooling.

## `sources/bpf-next/drivers/hwmon/pmbus/stef48h28.c`
- Purpose: Straightforward PMBus driver for ST `stef48h28` with fixed direct-mode coefficients.
- Important symbols/config: Single static `stef48h28_info` covering VIN/VOUT/IIN/IOUT/POWER/TEMP and two temperature channels via `PMBUS_HAVE_TEMP` and `PMBUS_HAVE_TEMP2`.
- Dependencies/integration: No custom callbacks or identify logic; probe delegates directly to `pmbus_do_probe()`.
- Risks/study notes: Behavior is entirely dictated by the hardcoded coefficients and PMBus core discovery of supported registers.

## `sources/bpf-next/drivers/hwmon/pmbus/stpddc60.c`
- Purpose: PMBus driver for ST `STPDDC60`/`bmr481` that bridges a mixed VID/LINEAR encoding model and offset-based VOUT fault thresholds.
- Important symbols/config: `stpddc60_read_byte_data()` forces `PMBUS_VOUT_MODE` to a linear value; `stpddc60_read_word_data()` strips exponent bits from vendor VOUT registers; `stpddc60_write_word_data()` translates absolute limits into offset registers `STPDDC60_MFR_OV_LIMIT_OFFSET`/`_UV_LIMIT_OFFSET`.
- Dependencies/integration: Probe validates `PMBUS_MFR_MODEL`, installs custom callbacks into a shared static `stpddc60_info`, then calls `pmbus_do_probe()` and marks VOUT fault-limit sensors for runtime updates with `pmbus_set_update()`.
- Risks/study notes: The driver presents a cleaner linear view than the hardware natively uses. VOUT limit writes are lossy because hardware stores only coarse 50 mV offsets relative to commanded VID VOUT.

## `sources/bpf-next/drivers/hwmon/pmbus/tda38640.c`
- Purpose: PMBus/regulator driver for Infineon `TDA38640`, with a workaround for SVID mode where the normal `OPERATION` register cannot control enable state.
- Important symbols/config: `struct tda38640_data` stores `en_pin_lvl`; `svid_mode()` uses a raw `i2c_transfer()` to inspect MTP data and infer enable polarity; custom byte callbacks remap `PB_OPERATION_CONTROL_ON` onto `PMBUS_ON_OFF_CONFIG` polarity changes.
- Dependencies/integration: Base telemetry is standard PMBus/core-driven. The workaround only activates when regulator support is enabled and DT property `infineon,en-pin-fixed-level` is present.
- Risks/study notes: This driver mixes PMBus helpers with raw I2C messages for hidden configuration. The SVID workaround intentionally manipulates `ON_OFF_CONFIG` instead of true PMBus power-control bits because the device ignores some standard semantics.

## `sources/bpf-next/drivers/hwmon/pmbus/tps25990.c`
- Purpose: Rich PMBus driver for TI `TPS25990` eFuse, exposing many manufacturer statistics/history registers through PMBus virtual sensors and adapting scaling to board-specific `Rimon`.
- Important symbols/config: Virtual mappings in `tps25990_read_word_data()`/`write_word_data()` cover min/avg/peak VIN/VOUT/IIN/PIN/TEMP, VMON, sample count, and reset-history operations; `tps25990_mfr_write_protect_*()` remap standard write-protect onto `TPS25990_MFR_WRITE_PROTECT`; probe rescales current/power `m` coefficients via `ti,rimon-micro-ohms`.
- Dependencies/integration: Heavily depends on PMBus core virtual-register machinery and optional regulator support. The base info advertises `PMBUS_HAVE_SAMPLES` so core sample attributes appear.
- Risks/study notes: Several standard-looking limits are actually byte-wide or nonlinear device-specific fields; the driver compensates by rescaling values before handing them to the core. Reset-history requests intentionally collapse per-sensor resets into one device-wide reset action.

## `sources/bpf-next/drivers/hwmon/pmbus/tps40422.c`
- Purpose: Minimal PMBus driver for TI `TPS40422`.
- Important symbols/config: `tps40422_info` defines two pages with linear formats and support for VOUT, IOUT, and secondary temperature (`TEMP2`) plus status bits.
- Dependencies/integration: No callbacks or identify step; probe is a direct `pmbus_do_probe()` call.
- Risks/study notes: The sparse `func[]` masks mean exposed sysfs depends almost entirely on PMBus core default behavior.

## `sources/bpf-next/drivers/hwmon/pmbus/tps53679.c`
- Purpose: Shared PMBus driver family for multiple TI digital VR controllers (`tps53647/67/76/79/81/85/88`) with variant-specific identification and per-phase handling.
- Important symbols/config: `tps53679_identify_mode()` decodes low VOUT-mode bits into `vr12`/`vr13`; `tps53676_identify()` parses block data to count active phases/pages; `tps53681_identify_*()` validates chip revision/device ID and per-page phase count; `tps53681_read_word_data()` overrides total IOUT reads to use phase `0x80`.
- Dependencies/integration: Probe clones a common info template, selects identify/read hooks by variant, then hands the result to the PMBus core. Multi-phase support relies on `info->pfunc[]` and phase-aware core attribute generation.
- Risks/study notes: Several variants require strong identity checks because register layouts are reused but not identical. TPS53681 total-current semantics are explicitly corrected because the datasheet behavior around phase `0xff` vs `0x80` is misleading.

## `sources/bpf-next/drivers/hwmon/pmbus/tps546d24.c`
- Purpose: PMBus driver for TI `TPS546D24` buck converter with a probe-time VOUT mode fixup.
- Important symbols/config: Static `tps546d24_info` uses linear formats; probe reads `PMBUS_VOUT_MODE` and clears bit 7 if set before invoking `pmbus_do_probe()`.
- Dependencies/integration: Otherwise fully PMBus-core-driven with OF/I2C matching only.
- Risks/study notes: Probe mutates device configuration up front. The code assumes clearing bit 7 is always the correct normalization before PMBus core format handling.
