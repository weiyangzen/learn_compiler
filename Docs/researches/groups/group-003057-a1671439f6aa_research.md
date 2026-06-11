## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm.c`
- Purpose: ARM/32-bit Exynos and S5PV210 SoC descriptor file for the generic Samsung pinctrl driver; it mostly declares per-SoC pin-bank layouts, controller instances, interrupt capabilities, and pad-retention policy.
- Important symbols: `bank_type_off`/`bank_type_alive` define register field widths and offsets; `s5pv210_pud_value_init()` overrides pull encoding; `s5pv210_retention_init()/disable()` use a mapped clock controller instead of PMU regmap; `exynos_shared_retention_refcnt` coordinates shared retention registers across controllers.
- SoC data: each SoC exports `const struct samsung_pinctrl_of_match_data ..._of_data`, built from `samsung_pin_ctrl[]` plus large `samsung_pin_bank_data[]` tables using `EXYNOS_PIN_BANK_EINTG/EINTN/EINTW`. Retention register sets are split for Exynos4 audio vs non-audio and for Exynos5420 vs older Exynos4.
- Integration role: these tables are consumed by `pinctrl-samsung.c` during probe via `of_match` + alias ID, while callbacks such as `exynos_eint_gpio_init`, `exynos_eint_wkup_init`, `exynos_pinctrl_suspend/resume`, and `exynos_retention_init` are implemented in `pinctrl-exynos.c`.
- Risks and study notes: bank ordering is contractually significant (“Must start with EINTG banks, ordered by EINT group number”), so descriptor edits can silently break interrupt routing; retention coverage differs by controller instance, so suspend/wakeup behavior must be reviewed per SoC, not assumed uniform.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm64.c`
- Purpose: ARM64/modern Exynos, Google GS101, ExynosAuto, Tesla FSD, and ARTPEC descriptor file; like the ARM version, it is primarily declarative SoC metadata plus a few shared bank-type/retention definitions.
- Important symbols: multiple bank-type variants (`exynos5433_*`, `exynos7870_bank_type_alive`, `exynos850_*`, `exynos8895_*`, `artpec_bank_type_off`) capture SoC-specific register encoding changes; `no_retention_data` is a deliberate “PMU-backed but empty” retention policy for GS101/ExynosAuto V920 paths.
- SoC data: each family defines controller-local bank arrays and `samsung_pin_ctrl[]` with selectively enabled hooks such as `exynos_eint_gpio_init`, `exynos_eint_wkup_init`, `gs101_pinctrl_suspend/resume`, or `exynosautov920_pinctrl_suspend/resume`; GS101/ExynosAuto V920 also use special bank macros carrying filter or per-bank EINT register offsets.
- Dependencies: depends on `pinctrl-exynos.h` macros and the runtime interrupt/suspend helpers in `pinctrl-exynos.c`; PMU retention register constants come from `exynos-regs-pmu.h`.
- Risks and study notes: this file is table-heavy and easy to regress by off-by-one bank size/offset mistakes; wakeup-capable banks, extra resource indices, and custom suspend hooks are mixed per-controller, so review by controller domain name (`ALIVE`, `CMGP`, `PERIC`, etc.) rather than by SoC alone.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.c`
- Purpose: Exynos-specific interrupt, wakeup-mask, suspend/resume, and retention-control implementation shared by the descriptor files.
- Important symbols: `struct exynos_irq_chip` wraps `irq_chip` plus register layout and wake-mask programming; `exynos_irq_mask/unmask/ack/set_type/request_resources/release_resources` implement per-pin GPIO/WKUP IRQ handling; `exynos_eint_gpio_init()` and `exynos_eint_wkup_init()` build IRQ domains and chained handlers; `exynos_retention_init()` installs regmap-backed retention control.
- Wakeup handling: `eint_wake_mask_values[MAX_WAKEUP_REG]` is the global software shadow for PMU wake masks; `exynos_wkup_irq_set_wake()` handles classic single-register SoCs, `gs101_wkup_irq_set_wake()` handles multi-register numbering, and `*_set_eint_wakeup_mask()` writes masks through PMU regmap or S5PV210 raw MMIO.
- Suspend/resume role: generic `exynos_pinctrl_suspend/resume()` save and restore EINT registers for GPIO banks, while `gs101_*` additionally flips filter mode between digital and analog on wakeup banks; `exynosautov920_*` uses per-bank offset fields instead of fixed legacy offsets.
- Risks and study notes: global state (`eint_wake_mask_values`, `eint_num`) is shared across all matched controllers in this translation unit, so behavior is cross-controller rather than per-instance; probe-time IRQ setup is dynamic and bank-type-sensitive, so descriptor bugs surface here as bad IRQ domains, wrong wake numbering, or restore-path register mismatches.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.h`
- Purpose: Exynos-specific constants, initializer macros, helper structs, and function prototypes used by both descriptor files and the Exynos runtime implementation.
- Important symbols: register offsets for GPIO/WKUP EINT blocks (`EXYNOS_GPIO_ECON_OFFSET`, `EXYNOS7_WKUP_*`, `EXYNOSAUTO_SVC_OFFSET`), trigger encodings, filter-bit definitions, and many bank-construction macros (`EXYNOS_PIN_BANK_*`, `EXYNOS5433_*`, `EXYNOS850_*`, `EXYNOSV920_*`, `GS101_*`, `ARTPEC_*`).
- Integration role: macros populate `struct samsung_pin_bank_data` with the right bank type, interrupt type, filter offset, and optional ExynosAuto per-bank EINT register offsets; `struct exynos_weint_data` and `struct exynos_muxed_weint_data` are the handler payloads used in `pinctrl-exynos.c`.
- Dependencies: assumes TU-local bank-type symbols such as `bank_type_off` or `exynos850_bank_type_off` exist where macros are expanded, which is why the descriptor `.c` files define them before using the macros.
- Risks and study notes: the macros are compact but encode important ABI-like layout decisions; because they rely on symbol names rather than passed arguments, moving them outside the intended source files would fail or subtly change behavior.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-s3c64xx.c`
- Purpose: S3C64xx-specific Samsung pinctrl backend, including its own external GPIO interrupt and wakeup-EINT0 handling distinct from Exynos.
- Important symbols: bank-type variants (`bank_type_4bit*`, `bank_type_2bit*`) and `PIN_BANK_*` macros define older register layouts and EINT function selectors; `s3c64xx_eint_gpio_init()` wires grouped GPIO EINT service-register dispatch, while `s3c64xx_eint_eint0_init()` manages dedicated wakeup EINT0-27 domains and chained handlers.
- Interrupt model: GPIO EINTs use service register decoding (`SERVICE_REG`) to identify group/pin at runtime; wakeup EINT0 lines are split across four chained parent IRQs with explicit demux ranges (`0-3`, `4-11`, `12-19`, `20-27`).
- Integration role: exports `s3c64xx_of_data` with one controller instance, custom pull encoding via `s3c64xx_pud_value_init()`, and its own EINT init hooks; the generic Samsung core still provides pinctrl/gpio registration and suspend framework.
- Risks and study notes: this backend does not reuse Exynos helpers, so old-S3C behavior must be analyzed separately; register/bitfield math is highly SoC-specific and dense, making it a likely source of regressions when changing masks, offsets, or bank definitions.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.c`
- Purpose: generic Samsung pinctrl/pinmux/pinconf/gpio platform driver shared by Exynos, S3C64xx, and related SoCs.
- Important symbols: DT mapping helpers (`samsung_dt_node_to_map`, `samsung_dt_subnode_to_map`) translate `samsung,pins`, `samsung,pin-function`, and config properties into `pinctrl_map`; pinmux/pinconf/gpio ops implement register read-modify-write using bank metadata; `samsung_pinctrl_get_soc_data()` instantiates runtime banks from SoC descriptor tables.
- Probe flow: `samsung_pinctrl_probe()` resolves SoC data from `of_match` plus `pinctrl` alias ID, maps up to two MMIO resources, initializes optional retention and `pclk`, registers pinctrl/gpio, calls SoC-specific EINT init hooks, then enables the controller.
- Power management: generic suspend/resume save per-bank registers for banks with powerdown config and then delegate to SoC callbacks for EINT state or wake-mask programming; retention enable/disable is bracketed around the PM callbacks.
- Risks and study notes: return values from `ctrl->eint_gpio_init()` and `ctrl->eint_wkup_init()` are ignored, so IRQ setup failures may not abort probe; DT function/group creation is driven only by visible child nodes and alias numbering, making DT shape and `pinctrl` aliases part of the effective interface.

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.h`
- Purpose: core Samsung pinctrl ABI for this driver family: enums, register-packing helpers, runtime/init-time data structures, and extern declarations for SoC descriptor tables.
- Important symbols: `enum pincfg_type`, `PINCFG_PACK/UNPACK`, `enum eint_type`, `struct samsung_pin_bank_type`, `struct samsung_pin_bank_data`, `struct samsung_pin_bank`, `struct samsung_retention_{data,ctrl}`, `struct samsung_pin_ctrl`, and `struct samsung_pinctrl_drv_data`.
- Integration role: the generic driver consumes `samsung_pin_ctrl`/`samsung_pin_bank_data`; SoC files populate them; Exynos-specific code attaches `struct exynos_irq_chip *irq_chip` and per-bank `soc_priv`; GPIO/pinctrl subsystems interact through embedded `gpio_chip`, `irq_domain`, and `pinctrl_gpio_range`.
- Configuration details: bank metadata includes both legacy fixed EINT offsets and newer per-bank register offsets (`eint_con_offset`, `eint_mask_offset`, `eint_pend_offset`, `eint_fltcon_offset`), enabling the same core to support older Exynos and newer GS101/ExynosAuto layouts.
- Risks and study notes: this header is the real contract boundary of the subsystem; field semantics are overloaded across SoC generations, so when reading a backend, first identify which subset of bank fields it actually uses.

## `sources/bpf-next/drivers/pinctrl/sophgo/Kconfig`
- Purpose: Kconfig surface for Sophgo pinctrl support, separating common framework enablement from SoC-family-specific modules.
- Important symbols: `PINCTRL_SOPHGO_COMMON` builds the shared library and selects generic pinctrl/pinmux/pinconf helpers; `PINCTRL_SOPHGO_CV18XX_OPS` and `PINCTRL_SOPHGO_SG2042_OPS` are internal bool feature gates for family-specific operation sets.
- SoC entries: `PINCTRL_SOPHGO_CV1800B`, `CV1812H`, `SG2000`, `SG2002`, `SG2042`, and `SG2044` are `tristate`, depend on `ARCH_SOPHGO || COMPILE_TEST` and `OF`, and each selects `PINCTRL_SOPHGO_COMMON` plus the relevant ops family.
- Integration role: this file controls which object files from `drivers/pinctrl/sophgo/Makefile` get linked and ensures common code is present whenever a concrete Sophgo driver is enabled.
- Risks and study notes: ops-family symbols are silent bools, so feature composition is indirect; adding a new SoC requires wiring both its top-level config and the right shared ops selector.

## `sources/bpf-next/drivers/pinctrl/sophgo/Makefile`
- Purpose: build composition for the Sophgo pinctrl subtree.
- Important symbols: `pinctrl-sophgo.o` is the shared library object and is assembled from `pinctrl-sophgo-common.o` plus optional family ops (`pinctrl-cv18xx.o`, `pinctrl-sg2042-ops.o`) under config control.
- SoC modules: standalone objects `pinctrl-cv1800b.o`, `pinctrl-cv1812h.o`, `pinctrl-sg2000.o`, `pinctrl-sg2002.o`, `pinctrl-sg2042.o`, and `pinctrl-sg2044.o` are built only when their corresponding Kconfig symbol is enabled.
- Integration role: concrete SoC drivers rely on symbols exported by the shared `pinctrl-sophgo.o`, so Kconfig’s `select PINCTRL_SOPHGO_COMMON` is required for correct linkage.
- Risks and study notes: family ops are linked into the common object rather than directly into each SoC object, so missing `select` relationships would manifest as unresolved-symbol or missing-behavior issues rather than obvious compile errors in the SoC file itself.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1800b.c`
- Purpose: generated Sophgo CV1800B SoC description and platform driver wrapper around the shared Sophgo/CV18xx pinctrl core.
- Important symbols: `enum CV1800B_POWER_DOMAIN` and `cv1800b_power_domain_desc[]` name the VDDIO domains; `cv1800b_get_pull_up/down()`, `cv1800b_get_oc_map()`, and `cv1800b_get_schmitt_map()` derive electrical characteristics from pin IO type plus runtime power state; `cv1800b_vddio_cfg_ops` exposes those policies to the common framework.
- Pin database: `cv1800b_pins[]` provides user-visible pin IDs/names, while `cv1800b_pin_data[]` maps each pin to power domain, IO type, mux register location, and pinconf area/registers using `CV1800_*` macros; mixed macros distinguish “function-only”, normal GPIO-capable, and dual-mux pins.
- Integration role: `cv1800b_pindata` bundles the descriptor with shared CV18xx ops (`cv1800_cfg_ops`, `cv1800_pctrl_ops`, `cv1800_pmx_ops`, `cv1800_pconf_ops`), and the driver binds through `sophgo_pinctrl_probe` on `"sophgo,cv1800b-pinctrl"`.
- Risks and study notes: electrical tables are power-state-dependent and return `-EINVAL` or `-ENOTSUPP` for unsupported combinations, so correct power-domain mapping is part of the functional contract; because the pin table is generated and register-heavy, bulk edits should be treated as data changes with high review burden rather than routine code cleanup.
