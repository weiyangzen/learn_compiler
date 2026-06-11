## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8180x.c`
- Purpose: Qualcomm SC8180x TLMM pinctrl driver for main GPIO/pinmux fabric, with both DT and ACPI support.
- Important symbols/config:
  - `sc8180x_tiles[]` and `sc8180x_tile_info[]` model the SoC’s three TLMM tiles (`south`, `east`, `west`).
  - `PINGROUP_OFFSET`, `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` generate `msm_pingroup` entries with register layout/bitfield metadata.
  - `sc8180x_pins[]`, `sc8180x_functions[]`, and `sc8180x_groups[]` are the core static pin database; pins `190-193` are special non-GPIO-style UFS/SDC pins.
  - Two `msm_pinctrl_soc_data` variants exist: full DT data (`sc8180x_pinctrl`) and reduced ACPI data (`sc8180x_acpi_pinctrl`).
- Dependencies: relies on `pinctrl-msm.h` infrastructure, Linux platform/of/acpi resource handling, and `msm_pinctrl_probe()`.
- Integration role:
  - Exposes mux options for camera, QUP, QDSS, PCIe, audio, display, UIM, USB PHY, etc.
  - `sc8180x_pinctrl_add_tile_resources()` is the distinctive integration point: ACPI supplies one TLMM memory resource, and this code splits it into tile-named resources so the generic MSM pinctrl core can probe it like DT.
  - `sc8180x_pdc_map[]` wires GPIOs to wake IRQ/PDC lines for suspend/wakeup behavior.
- Risks:
  - Very large hand-maintained tables; mismatches between `*_groups[]`, `sc8180x_groups[]`, and pin numbering are easy to introduce.
  - ACPI and DT paths differ materially: ACPI omits function tables/wakeirq map and uses `reserved_gpios`; bugs may be path-specific.
  - Resource-tree surgery in `sc8180x_pinctrl_add_tile_resources()` (`insert_resource`, `remove_resource`, `platform_device_add_resources`) is sensitive to parent/resource assumptions.
  - Some group lists contain duplicates (`gpio12`, `gpio177`, `gpio186`, `gpio188`, repeated `nav_pps` entries), which may be intentional but are worth auditing.
- Study notes: focus on how tile-aware offsets work, especially pins `177-189` using `PINGROUP_OFFSET(..., 0x1e000, ...)`, and how `ngpios` differs between DT (`191`) and ACPI (`190`).

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8280xp-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SC8280XP audio/low-power pins rather than the main TLMM block.
- Important symbols/config:
  - `enum lpass_lpi_functions` defines SoundWire, DMIC, I2S, WSA, quad MI2S, and external MCLK muxes.
  - `sc8280xp_lpi_pins[]` exposes 19 GPIO-style LPASS pins.
  - `sc8280xp_groups[]` uses `LPI_PINGROUP(...)` to encode per-pin mux options and a per-group numeric parameter; several pins use `LPI_NO_SLEW`.
  - `sc8280xp_lpi_data` packages pins/groups/functions for the common LPI probe path.
- Dependencies: built on `pinctrl-lpass-lpi.h`, `lpi_pinctrl_probe`, and `lpi_pinctrl_remove`.
- Integration role: supplies the static mux database for LPASS clients using `"qcom,sc8280xp-lpass-lpi-pinctrl"`; the common LPI framework handles registration.
- Risks:
  - Heavy mux overlap on a small pin set, especially between SoundWire, MI2S, and external MCLK signals.
  - No wakeirq/ACPI path here; this is a DT-only description layer.
  - Meaning of the numeric `LPI_PINGROUP` parameter depends on the shared header/core, so changes there could silently alter semantics.
- Study notes: compare pin reuse around `gpio0-5`, `gpio10-18`, and check `LPI_NO_SLEW` handling in the common LPI implementation.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8280xp.c`
- Purpose: main Qualcomm SC8280XP TLMM pinctrl driver.
- Important symbols/config:
  - `PINGROUP` defines standard MSM TLMM GPIO groups with `egpio_enable`/`egpio_present` bits, indicating special EGPIO-capable pins.
  - `sc8280xp_pins[]` defines 233 pins total; GPIOs are `0-227`, with `228-232` reserved for UFS reset/UFS1 reset/SDC2.
  - `enum sc8280xp_functions`, `sc8280xp_functions[]`, and `sc8280xp_groups[]` provide the SoC mux map for QUP, QSPI, RGMII, MI2S, PCIe, USB, display, debug, EMAC, and more.
  - `sc8280xp_pinctrl` sets `ngpios = 230`, a PDC wake map, and `egpio_func = 7`.
- Dependencies: `pinctrl-msm.h`, generic platform/of plumbing, and `msm_pinctrl_probe()`.
- Integration role:
  - DT-only platform driver matched by `"qcom,sc8280xp-tlmm"`.
  - Extends the common MSM pinctrl core with SC8280XP-specific tables and EGPIO support.
  - `sc8280xp_pdc_map[]` connects GPIOs to wake sources.
- Risks:
  - Very high static-data density; errors in any one function/group list are hard to detect by inspection.
  - EGPIO behavior depends on correct `egpio_present`/`egpio_enable` handling in the shared core and correct `egpio_func` indexing.
  - Several function group lists include repeated GPIO names (`emac0_ptp`, `emac1_ptp`, `qdss_cti`), which may encode multiple internal paths but complicate validation.
- Study notes: pay special attention to pins `189-227`, where `egpio` shows up as an alternate function, and to the distinction between `ngpios = 230` and total pin count `233`.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SDM660 audio pins; the file explicitly warns it is based on limited downstream information.
- Important symbols/config:
  - Functions are limited to comparator receive, DMIC, `mclk0`, and PDM-related signals.
  - `sdm660_lpi_pinctrl_groups[]` uses `LPI_PINGROUP_OFFSET(...)` with explicit per-pin register offsets, unlike newer LPI drivers that lean on default sequencing.
  - Variant flags: `LPI_FLAG_SLEW_RATE_SAME_REG | LPI_FLAG_USE_PREDEFINED_PIN_OFFSET`.
- Dependencies: `pinctrl-lpass-lpi.h`, Linux pinctrl/platform core, `lpi_pinctrl_probe/remove`.
- Integration role: provides DT data for `"qcom,sdm660-lpass-lpi-pinctrl"` and relies on the shared LPI implementation for runtime behavior.
- Risks:
  - The top-of-file warning is the main research signal: mux/register layout may be incomplete or wrong relative to hardware.
  - Hard-coded irregular offsets (`0x0000` through `0xb010`) are brittle and likely copied from downstream register knowledge.
  - Many pins are declared with no alternate function data, so coverage may be partial.
- Study notes: validate this file against the shared `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` path first; compare its signal set and offsets with the SDM670 LPI driver for patterns and divergences.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660.c`
- Purpose: main TLMM pinctrl driver for SDM660/SDM630.
- Important symbols/config:
  - Three tiles are modeled explicitly via `sdm660_tiles[]` and per-group `.tile` assignments (`NORTH`, `CENTER`, `SOUTH`).
  - `sdm660_pins[]` exposes GPIOs `0-113` plus SDC1/SDC2/SDC1_RCLK pins `114-120`.
  - The mux namespace is broad: BLSP SPI/I2C/UART/UIM, camera, QDSS, QSPI, MI2S, UIM, GPS/nav, vsense, SSC, power/debug, etc.
  - `sdm660_groups[]` maps each pin to up to 10 mux options; `sdm660_mpm_map[]` provides wakeup routing.
- Dependencies: `pinctrl-msm.h`, generic platform/of driver flow, `msm_pinctrl_probe()`.
- Integration role:
  - Matches both `"qcom,sdm660-pinctrl"` and `"qcom,sdm630-pinctrl"`.
  - Uses the generic MSM core plus SoC tables to expose TLMM pinctrl/gpio behavior.
  - SD card pins are represented as separate fixed-function groups via `SDC_QDSD_PINGROUP`.
- Risks:
  - Large function surface with many similarly named variants (`phase_flag0..31`, `qdss_gpio0..15`, multiple BLSP routing options) is error-prone.
  - Some group definitions are effectively placeholders with all `_` functions, so consumers must not assume every pin has meaningful muxing.
  - Tile assignment is part of correctness here; a bad `.tile` can break register addressing even if pin numbers are right.
- Study notes: track how numbered QDSS/phase-flag functions differ from aggregate `qdss_gpio`/`gpio`; also note that `ngpios = 114` excludes the SDC-only pins.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SDM670.
- Important symbols/config:
  - Exposes DMIC, `i2s1_*`, `mclk0`, PDM, `slimbus_clk`, `comp_rx`, and `lpi_cdc_rst`.
  - `sdm670_lpi_pinctrl_groups[]` uses `LPI_PINGROUP(...)` without explicit offsets; all groups use `LPI_NO_SLEW`.
  - Variant flags only set `LPI_FLAG_SLEW_RATE_SAME_REG`.
- Dependencies: `pinctrl-lpass-lpi.h`, shared LPI probe/remove helpers, DT match `"qcom,sdm670-lpass-lpi-pinctrl"`.
- Integration role: static description layer for LPASS low-power audio pinmuxing on SDM670.
- Risks:
  - Overlapping assignments are dense: e.g. `gpio19` is both `mclk0` and `pdm_sync`, `gpio29` is both `dmic2_data` and `lpi_cdc_rst`.
  - This driver assumes the generic LPI register stride/layout; if SDM670 needs pin-specific offsets, the shared path must already encode that.
- Study notes: compare directly with the SDM660 LPI file; same 32-pin shape, but SDM670 drops predefined offsets and adds `i2s1`/`slimbus_clk`.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670.c`
- Purpose: main TLMM pinctrl driver for SDM670.
- Important symbols/config:
  - Register base is encoded directly in each group via `NORTH`, `SOUTH`, `WEST` constants, rather than via a named tile array.
  - `PINGROUP_DUMMY` is a key design choice: unavailable/unrequestable GPIO numbers still get placeholder group entries so group indexes stay aligned with pin numbers.
  - `sdm670_pins[]` has GPIOs `0-149` plus `ufs_reset` and SDC1/SDC2 pins `150-157`; `ngpios = 151`.
  - `sdm670_reserved_gpios[]` and `sdm670_pdc_map[]` constrain usable GPIOs and wake routing; `wakeirq_dual_edge_errata = true`.
- Dependencies: `pinctrl-msm.h`, common MSM probe path, DT platform driver.
- Integration role:
  - Provides the mux map for QUP, QDSS, TSIF, TGU, PCIe, audio, UIM, GPS/nav, qlink, and storage pins.
  - Dummy groups and reserved GPIOs are part of the public behavior exposed through the shared core.
- Risks:
  - Sparse numbering is intentional; clients must not request dummy groups like `58-64`, `69-74`, or `104`.
  - Several lists intentionally repeat GPIO names (`nav_pps`, `gps_tx`), which can obscure whether duplication is semantic or accidental.
  - Mixed register bases plus dummy slots make off-by-one/indexing mistakes particularly easy during maintenance.
- Study notes: understand why `gpio_groups[]` omits dummy/reserved numbers, and how `PINGROUP_DUMMY` preserves pinctrl-core indexing while denying control over unavailable pins.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm845.c`
- Purpose: main TLMM pinctrl driver for SDM845, supporting both DT and ACPI.
- Important symbols/config:
  - `PINGROUP` allows 11 mux entries per pin, reflecting the larger mux space on this SoC.
  - Bases `NORTH`, `SOUTH`, and `EAST` are added directly into register addresses.
  - `sdm845_pinctrl` is the DT path with functions/wakeirq map/dual-edge errata; `sdm845_acpi_pinctrl` is a reduced ACPI path with reserved GPIOs and no function table.
  - `sdm845_pinctrl_probe()` explicitly branches between OF and ACPI using `has_acpi_companion()`.
- Dependencies: `pinctrl-msm.h`, Linux ACPI/OF/platform helpers, `msm_pinctrl_dev_pm_ops`, `msm_pinctrl_probe()`.
- Integration role:
  - Matches `"qcom,sdm845-pinctrl"` in DT and `"QCOM0217"` via ACPI.
  - Supplies muxing for QUP, QDSS, PCIe, storage, audio, UIM, qlink, debug, and display-related signals.
  - Wakeup behavior is driven by `sdm845_pdc_map[]`; power management hooks are attached in the platform driver.
- Risks:
  - DT and ACPI expose different capability sets; ACPI omits functions and wakeirq data, so feature behavior may diverge by firmware path.
  - Large manually curated tables remain the primary maintenance hazard; repeated group entries (`nav_pps`, `qdss_cti`, etc.) deserve extra scrutiny.
  - `ngpios` differs between DT (`151`) and ACPI (`150`), which matters for consumers assuming identical GPIO space.
- Study notes: compare with SDM670 closely; the structure is similar, but SDM845 adds ACPI support, `btfm_slimbus`, `audio_ref`, `spkr_i2s`, and slightly different phase/QSPI wiring.
