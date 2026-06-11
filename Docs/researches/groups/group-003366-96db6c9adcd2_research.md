## `sources/bpf-next/drivers/thermal/renesas/rzg3e_thermal.c`
- Purpose/integration: Renesas RZ/G3E/RZT2H TSU platform driver; maps TSU MMIO, reads trim either from DT syscon (`renesas,tsu-trim`) or SiP SMC, registers one DT thermal zone plus hwmon, and relies heavily on runtime PM and reset control.
- Key points/risks/study: Core symbols are `rzg3e_thermal_priv/info`, `rzg3e_thermal_power_on/off()`, linear code/temp conversion helpers, IRQ compare handling, and PM callbacks; probe validates trim values and clock minimum (`24 MHz`). Risks: SMC trim path has no explicit firmware error check, `set_trips()` depends on compare IRQ plus conversion kick rather than continuous monitoring, and correctness is tightly coupled to datasheet timing/register sequencing.

## `sources/bpf-next/drivers/thermal/renesas/rzg3s_thermal.c`
- Purpose/integration: Simpler Renesas RZ/G3S thermal driver that uses an IIO channel named `tsu` for raw samples while controlling TSU enable/output bits via MMIO; exposes one thermal zone with `.get_temp` and `.change_mode`.
- Key points/risks/study: `rzg3s_thermal_get_temp()` averages 8 raw reads with mandated microsecond delays and converts via fixed calibration formula using OTP or software fallback trim; PM is autosuspend-only plus system sleep reset handling. Risk: `rzg3s_thermal_set_mode()` silently returns on PM failure, while `change_mode()` still updates `priv->mode`, so software state can diverge from hardware.

## `sources/bpf-next/drivers/thermal/rockchip_thermal.c`
- Purpose/integration: Large multi-SoC Rockchip TSADC driver with per-SoC register programming, code/temp lookup tables, alarm/tshut programming, optional GRF access, nvmem trim ingestion, multiple thermal zones, and manual hwmon registration.
- Key points/risks/study: Main abstractions are `chip_tsadc_table`, `rockchip_tsadc_chip`, `rockchip_thermal_data/sensor`; table interpolation (`rk_tsadcv2_*`), SoC-specific init/control/alarm/tshut ops, DT parsing (`rockchip,hw-tshut-*`, `rockchip,grf`), and optional trim conversion via `get_trim_code`. Risks: `rockchip_configure_from_dt()` ignores the return from `rockchip_get_trim_configuration()`, `rockchip_thermal_get_temp()` subtracts trim even if raw read failed, and SoC support correctness depends on matching the right table/mask/sort mode combo.

## `sources/bpf-next/drivers/thermal/samsung/Kconfig`
- Purpose/integration: Declares `CONFIG_EXYNOS_THERMAL` as the build gate for Samsung Exynos TMU support; depends on `THERMAL_OF` and `HAS_IOMEM`.
- Key points/risks/study: Help text makes clear this is the umbrella Exynos core TMU driver using DT thermal APIs; no subordinate options here. Risk is configuration-only: if DT thermal support is absent, the driver cannot build.

## `sources/bpf-next/drivers/thermal/samsung/Makefile`
- Purpose/integration: Builds `exynos_thermal.o` from `exynos_tmu.o` when `CONFIG_EXYNOS_THERMAL=y/m`.
- Key points/risks/study: There is a single translation unit backing the Samsung thermal driver in this subset; no split per-SoC object layout here. Study note: all SoC specialization is handled inside `exynos_tmu.c`, not the build system.

## `sources/bpf-next/drivers/thermal/samsung/exynos_tmu.c`
- Purpose/integration: Unified Exynos TMU driver spanning multiple SoCs, with SoC-specific register layouts, trim decoding, threshold programming, optional thermal emulation, shared IRQ handling, DT-based matching, and thermal zone registration.
- Key points/risks/study: `exynos_tmu_data` carries both hardware resources and a large function-pointer vtable selected in `exynos_map_dt_data()`; common helpers convert temp/code, sanitize efuse trim, gate clocks around MMIO, and update threshold bitfields. Risks: many SoC branches encode subtly different semantics; clock enable/disable uses plain `clk_enable/disable` after `clk_prepare`, and resume reinitializes hardware but does not visibly reapply dynamic trips beyond framework-driven updates.

## `sources/bpf-next/drivers/thermal/spear_thermal.c`
- Purpose/integration: Minimal ST SPEAr thermal driver that reads a 7-bit temperature field directly from one MMIO register, exposes a tripless thermal zone, and toggles sensor enable bits plus clock on suspend/resume.
- Key points/risks/study: Important symbols are `spear_thermal_dev`, DT property `st,thermal-flags`, `thermal_tripless_zone_device_register()`, and the simple `raw * 1000` conversion. Risks: no calibration/overflow/error handling, temperature validity is assumed after hardware-specific startup delay mentioned only in comments, and suspend/resume blindly rewrites enable flags.

## `sources/bpf-next/drivers/thermal/sprd_thermal.c`
- Purpose/integration: Spreadtrum/Unisoc thermal controller driver with per-sensor thermal zones, efuse-based calibration from nvmem cells, threshold programming for hardware overheat protection, and explicit startup polling before first reads.
- Key points/risks/study: Main pieces are `sprd_thermal_data/sensor`, variant constants (`ideal_k`, `ideal_b`), calibration readers (`thm_sign_cal`, `thm_ratio_cal`, `sen_delta_cal`), linear raw/temp conversion helpers, and enable/ready flows (`sprd_thm_set_ready()`, `sprd_thm_wait_temp_ready()`). Risks: calibration comment/defaults do not match the implemented offset formula (`64` in comment/default, but code uses `(dt_offset - 128) * 250`), no IRQ handler is registered despite interrupt enable, and `nr_sensors` comes from child count while child `reg` values are trusted for array placement.

## `sources/bpf-next/drivers/thermal/st/Kconfig`
- Purpose/integration: Defines ST thermal build switches: generic `ST_THERMAL`, memory-mapped STi implementation `ST_THERMAL_MEMMAP`, and STM32-specific `STM32_THERMAL`.
- Key points/risks/study: `ST_THERMAL_MEMMAP` selects `ST_THERMAL`; `STM32_THERMAL` depends on `MACH_STM32MP157` and defaults to `y`. Study note: this split mirrors the code layout into reusable ST core vs independent STM32 driver.

## `sources/bpf-next/drivers/thermal/st/Makefile`
- Purpose/integration: Compiles the ST thermal core and two concrete backends: `st_thermal.o`, `st_thermal_memmap.o`, and `stm_thermal.o`.
- Key points/risks/study: `CONFIG_ST_THERMAL` builds only the reusable core; `CONFIG_ST_THERMAL_MEMMAP` and `CONFIG_STM32_THERMAL` add platform drivers on top. This file confirms STM32 does not reuse the STi core path.

## `sources/bpf-next/drivers/thermal/st/st_thermal.c`
- Purpose/integration: Shared STi thermal core that allocates common regmap fields, powers sensors on/off, applies default calibration if bootloader did not, registers DT thermal zones/hwmon, and exposes common suspend/resume helpers.
- Key points/risks/study: Central abstractions are `st_thermal_sensor`, `st_thermal_compat_data`, and backend ops (`power_ctrl`, `regmap_init`, IRQ hooks); `st_thermal_register()` wires backend-specific data into the generic flow. Risks: exported unregister path mixes devm-managed zone registration with explicit unregister/removal helpers, and calibration fallback only checks whether `DCORRECT` is zero, not whether an existing value is sane.

## `sources/bpf-next/drivers/thermal/st/st_thermal.h`
- Purpose/integration: Public internal header for STi thermal core/backends; defines regfield IDs, sensor power states, backend ops contract, compat data, and shared sensor state.
- Key points/risks/study: The key integration surface is `struct st_thermal_sensor_ops` and `struct st_thermal_compat_data`; backends are expected to provide regmap init, power control, optional IRQ setup, and regfield allocation beyond the common `DCORRECT/OVERFLOW/DATA`. Study note: comments still mention older names like `do_memmap_regmap`/`register_irq`, but actual function pointer names are `regmap_init` and `register_enable_irq`.

## `sources/bpf-next/drivers/thermal/st/st_thermal_memmap.c`
- Purpose/integration: STi memory-mapped backend for the shared ST thermal core; sets up a MMIO regmap, allocates interrupt-specific fields, programs critical threshold IRQs, and delegates most lifecycle handling to `st_thermal_register()/unregister()`.
- Key points/risks/study: Important symbols are `st_mmap_thermal_regfields`, `st_mmap_sensor_ops`, `st_407_cdata`, and the IRQ handler that simply notifies the thermal zone. Risks: only one compatible (`st,stih407-thermal`) is present, critical trip is hardcoded from compat data rather than DT, and IRQ re-enable semantics depend on core resume plus backend `enable_irq()`.

## `sources/bpf-next/drivers/thermal/st/stm_thermal.c`
- Purpose/integration: Independent STM32 DTS thermal driver that calibrates sensor timing from factory registers, converts measured periods to temperature, supports high/low trip IRQs, and registers one thermal zone plus hwmon.
- Key points/risks/study: Key flows are `stm_thermal_prepare()`, `stm_sensor_power_on/off()`, threshold conversion via `stm_thermal_calculate_threshold()`, and IRQ ack/re-enable in `stm_thermal_irq_handler()`; it uses register-derived `t0`, `fmt0`, and `ramp_coeff` rather than nvmem. Risks: threshold interrupt naming is inverted in `stm_enable_irq()` (`low_temp_enabled` enables `HIGH_THRESHOLD` and vice versa), and the factory `TS1_T0` decoding is binary-only (`30C` vs `130C`) from a masked field, so correctness depends on exact register encoding.

## `sources/bpf-next/drivers/thermal/sun8i_thermal.c`
- Purpose/integration: Allwinner THS driver supporting multiple SoC generations with per-SoC formulas, efuse-based calibration, optional SRAM bit workaround, IRQ-driven zone updates, and multiple thermal zones/hwmon instances.
- Key points/risks/study: Main abstractions are `ths_thermal_chip` and `ths_device`; SoC descriptors supply sensor count, resource requirements, calibration/init/IRQ/temp callbacks, while common code handles clocks/resets/regmap/nvmem and zone registration. Risks: `clk_set_rate(tmdev->mod_clk, 24000000)` is called unconditionally even for chips without `mod_clk`, some zone registration failures are intentionally ignored and leave partial functionality, and calibration failures are sometimes softened to warnings, reducing accuracy silently.

## `sources/bpf-next/drivers/thermal/tegra/Kconfig`
- Purpose/integration: Top-level Tegra thermal menu declaring build options for SOCTHERM, BPMP thermal, and legacy Tegra30 tsensor support.
- Key points/risks/study: `TEGRA_SOCTHERM` is the key option for the files in this subset; `TEGRA_BPMP_THERMAL` depends on BPMP support, and `TEGRA30_TSENSOR` targets Tegra3x. This menu is architecture-gated by `ARCH_TEGRA || COMPILE_TEST`.

## `sources/bpf-next/drivers/thermal/tegra/Makefile`
- Purpose/integration: Builds Tegra thermal objects; `tegra-soctherm.o` is a composite of common `soctherm.o`, `soctherm-fuse.o`, and SoC-specific source files selected by architecture configs.
- Key points/risks/study: This file shows the split between generic SOCTHERM logic and per-SoC description files that are not included in the prompt. Study note: the common code in this subset depends on external `tegra114/124/132/210-soctherm.o` data definitions.

## `sources/bpf-next/drivers/thermal/tegra/soctherm-fuse.c`
- Purpose/integration: Computes SOCTHERM calibration coefficients from Tegra fuse registers and shared tsensor calibration state, producing packed `THERMA/THERMB` values for `SENSOR_CONFIG2`.
- Key points/risks/study: Important symbols are `div64_s64_precise()`, `tegra_calc_shared_calib()`, and `tegra_calc_tsensor_calib()`; the code handles different fuse layouts through `tegra_soctherm_fuse` metadata and applies per-sensor alpha/beta corrections. Risk: `tegra_calc_shared_calib()` appears to sign-extend `val` rather than extracted `shifted_cp`, which deserves scrutiny because it can corrupt shared CP calibration.

## `sources/bpf-next/drivers/thermal/tegra/soctherm.c`
- Purpose/integration: Main Tegra SOCTHERM driver that initializes raw tsensors, computes and writes calibration, registers thermal zones per sensor group, programs hardware thermtrip/throttle behavior, exposes cooling devices for HW throttles, handles thermal and over-current IRQs, and supports debugfs plus suspend/resume.
- Key points/risks/study: Core structures are `tegra_soctherm`, `tegra_thermctl_zone`, and `soctherm_throt_cfg`; study the flows `tegra_soctherm_probe()`, `soctherm_init()`, `tegra_soctherm_set_hwtrips()`, IRQ threading, and the split between CCROC-backed vs direct pulse-skip programming. Risks: code assumes external SoC data tables are correct, OC IRQ infrastructure is global/static (`soc_irq_cdata`) rather than per-device, and failure paths after partial thermal/cooling registration mostly just disable clocks without explicit teardown.

## `sources/bpf-next/drivers/thermal/tegra/soctherm.h`
- Purpose/integration: Internal header defining SOCTHERM register masks, sensor/group/fuse metadata structures, calibration interfaces, and extern SoC descriptor declarations used by common and per-SoC Tegra code.
- Key points/risks/study: The most important contracts are `tegra_tsensor_group`, `tegra_tsensor`, `tegra_soctherm_fuse`, and `tegra_soctherm_soc`; they describe how common code locates temps, thresholds, thermtrip masks, and fuse layouts. Study note: many register bit meanings are intentionally deferred to per-SoC source files via masks/offsets stored in these structs.
