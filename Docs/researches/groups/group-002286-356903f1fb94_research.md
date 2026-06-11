## `sources/bpf-next/drivers/mfd/cs40l50-core.c`

- Purpose: transport-independent MFD core for the CS40L50 haptics device; sets up regmap/IRQ/DSP/runtime-PM, loads firmware asynchronously, and instantiates `cs40l50-codec` and `cs40l50-vibra` children after DSP bringup.
- Important symbols/configuration: `cs40l50_regmap` exports a 32-bit big-endian regmap; `cs40l50_irq_chip` maps 8 hardware/DSP IRQs over 22 status/mask registers with `runtime_pm = true`; `cs40l50_dsp_write()` retries queue writes and polls for DSP ACK; `cs40l50_dsp_regions[]` describes HALO PM/XM/YM memory windows; `cs40l50_internal_vamp_config[]` and `cs40l50_irq_mask_override[]` are applied both to live registers and the DSP power-on write sequence.
- Dependencies/integration: relies on Cirrus DSP firmware helpers (`cs_dsp_*`, `wmfw.h`), Linux regmap IRQ, regulators, GPIO reset, runtime PM, and constants/struct layout from `linux/mfd/cs40l50.h`; `cs40l50_probe()` is the common entry used by the I2C/SPI frontends.
- Risks: firmware download is split across nested `request_firmware_nowait()` callbacks, so failure paths are asynchronous; the global mutable `cs40l50_irqs[]` stores per-device `virq` values in static storage, which is awkward if multiple instances exist; many `regmap_write()` calls in MCU/DSP flows do not check return values; firmware pointers are released after initial bringup, so any later reuse of `cs40l50->fw/bin` would need scrutiny.
- Study notes: the DSP lifecycle is `init -> request wmfw -> optional wavetable -> reset_dsp -> run -> post_run`; runtime suspend/resume is implemented as DSP queue commands (`ALLOW_HIBER` / `PREVENT_HIBER`) instead of fully powering down the chip.

## `sources/bpf-next/drivers/mfd/cs40l50-i2c.c`

- Purpose: thin I2C transport wrapper that allocates `struct cs40l50`, binds client data, builds an I2C regmap, and hands off to `cs40l50_probe()`.
- Important symbols/configuration: `devm_regmap_init_i2c(i2c, &cs40l50_regmap)` reuses the core’s exported big-endian regmap config; driver matches `"cs40l50"` via both `i2c_device_id` and OF compatible `"cirrus,cs40l50"`; PM hooks come from `cs40l50_pm_ops`.
- Dependencies/integration: depends entirely on the core file for device logic and teardown (`cs40l50_probe()`, `cs40l50_remove()`); only transport-specific data populated here are `dev`, `irq`, and the I2C regmap.
- Risks: no extra bus-specific validation or recovery exists here, so regmap init and IRQ correctness must fully come from platform description and the shared core.
- Study notes: this file is intentionally minimal; all interesting behavior is in `cs40l50-core.c`.

## `sources/bpf-next/drivers/mfd/cs40l50-spi.c`

- Purpose: SPI equivalent of the I2C wrapper, with the same allocation/setup pattern and common-core handoff.
- Important symbols/configuration: `devm_regmap_init_spi(spi, &cs40l50_regmap)` uses the same exported 32-bit big-endian core regmap; matches `"cs40l50"` and OF compatible `"cirrus,cs40l50"`; uses `cs40l50_pm_ops`.
- Dependencies/integration: integrates with the shared core through `cs40l50_probe()` and `cs40l50_remove()`; only SPI transport details are provided locally.
- Risks: same as the I2C frontend, with no SPI-specific tuning or error handling visible in this wrapper.
- Study notes: the dual frontends show the core was designed to be bus-agnostic once a `regmap` and IRQ number exist.

## `sources/bpf-next/drivers/mfd/cs42l43-i2c.c`

- Purpose: I2C frontend for the CS42L43 family; creates the bus-specific regmap and passes a populated `struct cs42l43` into the common core probe.
- Important symbols/configuration: `cs42l43_i2c_regmap` is 32-bit/4-byte stride, big-endian, capped at `CS42L43_MCU_RAM_MAX`, with readable/volatile/precious callbacks and `REGCACHE_MAPLE`; probe sets `attached = true` because I2C devices are inherently present; `variant_id` comes from match data, supporting both CS42L43 and CS42L43B via OF and ACPI IDs.
- Dependencies/integration: uses exported defaults and register filters from the core (`cs42l43_reg_default`, `cs42l43_*_register`); hands off to `cs42l43_dev_probe()`, which owns power, firmware, IRQ, and child-device setup.
- Risks: variant selection depends on correct firmware/DT/ACPI match data; a bad match would poison later variant-specific register filtering and boot logic.
- Study notes: compare with the SoundWire frontend: same core struct, but different transport assumptions and different regmap endianness.

## `sources/bpf-next/drivers/mfd/cs42l43-sdw.c`

- Purpose: SoundWire frontend for CS42L43/CS42L43B, adding bus property negotiation, attach/detach tracking, and a SoundWire-specific regmap before invoking the common core.
- Important symbols/configuration: `cs42l43_sdw_regmap` is little-endian, unlike the I2C version; `cs42l43_read_prop()` advertises 4 source ports and 3 sink ports with up to 24-bit words, paging, wake capability, and the parity quirk; `cs42l43_sdw_update_status()` maintains `attached` state and completion objects; `cs42l43_sdw_bus_config()` caches half the current data-rate frequency into `sdw_freq` and blocks changes while the PLL is active.
- Dependencies/integration: depends on SoundWire core APIs (`sdw_*`), the shared CS42L43 core header, and the common `cs42l43_dev_probe()` path; interrupt handling is split between regmap-IRQ in the core and `cs42l43_sdw_interrupt()` for extra Cirrus GEN_INT cleanup.
- Risks: several `sdw_write_no_pm()`/`sdw_read_no_pm()` results are ignored, so bus-side failures during attach/interrupt cleanup may go unnoticed; transport endianness differences mean using the wrong regmap config would be fatal.
- Study notes: attach/detach completions are central to the common core’s reset/firmware state machine; this file provides the synchronization that `cs42l43.c` waits on.

## `sources/bpf-next/drivers/mfd/cs42l43.c`

- Purpose: main CS42L43 family core driver implementing power sequencing, register-cache policy, firmware/MCU update state machine, IRQ setup, runtime/system PM, and MFD child creation.
- Important symbols/configuration: `struct cs42l43_patch_header` describes the firmware blob header; `cs42l43_reva_patch[]` is a post-boot register patch; `cs42l43_reg_default[]` exports 189 register defaults; `cs42l43_readable_register()`, `cs42l43_precious_register()`, and `cs42l43_volatile_register()` provide variant-aware regmap filtering; `cs42l43_irq_chip` defines regmap IRQ mapping; `cs42l43_devs[]` creates `cs42l43-pinctrl`, `cs42l43-spi`, and `cs42l43-codec` children.
- Dependencies/integration: uses regulators, reset GPIO, PM runtime, regcache, firmware loading, workqueues, SoundWire attach/detach completions, and bus frontends that prefill `variant_id`, `irq`, `regmap`, and optional `sdw`; exports `cs42l43_dev_probe()` and `cs42l43_pm_ops` for transport drivers.
- Risks: boot is deferred to async `boot_work`, so probe success does not mean firmware, IRQs, or child MFD devices are ready yet; control flow intentionally uses `-EAGAIN` as “continue state machine” rather than error, which is easy to misread; many register writes in reset/update paths ignore return codes; `regmap_bulk_write()` in firmware loading assumes a word-oriented payload (`firmware->size / sizeof(u32)`).
- Study notes: the MCU update loop toggles between boot stages 2/3/4, applies `cs42l43.bin` if needed, then disables the firmware so the host can own registers; runtime resume detects spontaneous resets via `CS42L43_RELID` as a canary and reruns the MCU handling before `regcache_sync()`.

## `sources/bpf-next/drivers/mfd/cs42l43.h`

- Purpose: private internal header exposing the common CS42L43 core API and regmap metadata to the transport-specific source files.
- Important symbols/configuration: `CS42L43_N_DEFAULTS` fixes the exported default-register table size at 189; declares `cs42l43_pm_ops`, `cs42l43_reg_default[]`, register filter helpers, and `cs42l43_dev_probe()`.
- Dependencies/integration: included by both the I2C and SoundWire frontends so they can share the same regmap callbacks, defaults, and PM object without depending on non-exported core internals.
- Risks: `CS42L43_N_DEFAULTS` is a hand-maintained constant tied to the table definition in `cs42l43.c`; drift would break the declaration contract.
- Study notes: this header is deliberately narrow; almost all behavior stays in `cs42l43.c`.

## `sources/bpf-next/drivers/mfd/cs47l15-tables.c`

- Purpose: data/descriptor file for the CS47L15 Madera-family codec, exporting register patches and four regmap configurations for 16-bit vs 32-bit access over SPI or I2C.
- Important symbols/configuration: `cs47l15_patch()` applies `cs47l15_reva_16_patch[]`; `cs47l15_reg_default[]` is the large reset/default register table used by 16-bit regmaps; `cs47l15_is_adsp_memory()` identifies DSP memory windows; `cs47l15_16bit_*` and `cs47l15_32bit_*` readable/volatile callbacks split control-register space from DSP/wavesequencer/OTP space; exported configs differ in `pad_bits`, `val_bits`, `reg_stride`, and max register.
- Dependencies/integration: depends on Madera register definitions and a `struct madera` device carrying `dev` and `regmap`; transport or parent MFD drivers choose the matching exported regmap config based on bus and access width.
- Risks: the switch-heavy readable/volatile filters and large default table are hand-maintained and easy to drift from hardware revisions; selecting the wrong exported regmap config would corrupt framing/stride/endian behavior; the 32-bit configs have no default table, so cache behavior differs from 16-bit mode.
- Study notes: this file is mostly declarative infrastructure; the interesting architectural split is that low register space is treated as 16-bit control space while DSP/sequence regions use separate 32-bit regmaps.

## `sources/bpf-next/drivers/mfd/cs47l24-tables.c`

- Purpose: CS47L24 Arizona-family support tables, covering a small silicon patch, a regmap IRQ description, a large register-default table, and a single exported SPI regmap configuration.
- Important symbols/configuration: `cs47l24_patch()` applies `cs47l24_reva_patch[]`; `cs47l24_irqs[]` populates sparse `ARIZONA_NUM_IRQ` mappings and is wrapped by exported `cs47l24_irq`; `cs47l24_reg_default[]` seeds maple cache state; `cs47l24_is_adsp_memory()` marks DSP2/DSP3 PM/ZM/XM/YM ranges; `cs47l24_spi_regmap` is 32-bit-addressed, 16-bit-value, big-endian SPI with readable/volatile filters and a large max register.
- Dependencies/integration: depends on Arizona core/register headers and a parent `struct arizona`; other drivers can reuse the exported patch, IRQ chip, and SPI regmap when instantiating the device.
- Risks: large handwritten register/filter tables are brittle; only the SPI regmap is visible here, so transport coverage is incomplete in this subset; `CS47L24_NUM_ISR` is defined but unused in the shown code, which may indicate leftover scaffolding.
- Study notes: unlike `cs47l15-tables.c`, this file also exports IRQ topology, not just regmap data; DSP memory is treated as readable/volatile wholesale once the address falls inside the defined ranges.
