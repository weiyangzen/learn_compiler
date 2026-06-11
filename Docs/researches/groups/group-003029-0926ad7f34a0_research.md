## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8996.c`
- Purpose: SoC-specific Qualcomm TLMM pinctrl description for `msm8996`, wiring Linux pinctrl/gpio requests to register offsets, mux options, and wake IRQ routing.
- Important symbols/config: `PINGROUP()` defines per-GPIO register layout with `REG_SIZE 0x1000`, fixed mux/pull/drive/IRQ bit positions, and 10 mux slots per pin; `SDC_QDSD_PINGROUP()` models non-GPIO SD controller pins with no mux/IRQ fields. `msm8996_pins` exposes GPIO `0..149` plus dedicated SDC pins `150..156`.
- Data model: `enum msm8996_functions` is the mux ID space; `gpio_groups[]` and the many `*_groups[]` arrays map logical functions to pin names; `msm8996_functions[]` publishes the functions to the common core; `msm8996_groups[]` is the authoritative mux matrix.
- Dependencies/integration: depends on shared `pinctrl-msm.h` types/macros and `msm_pinctrl_probe()`. The driver binds to DT compatible `qcom,msm8996-pinctrl` and registers via `arch_initcall`.
- Wake/ABI relevance: `msm8996_mpm_map[]` hard-codes GPIO-to-MPM wakeirq mapping; pin names, group names, and the DT compatible string are the visible interface other kernel subsystems and device trees consume.
- Risks/study notes: tables are large and hand-maintained, so enum/function/group ordering drift is the main maintenance hazard. Several pins expose many overlapping debug/test functions (`qdss_*`, `atest_*`, `dac_calib*`), so checking conflicts means reading both the `*_groups[]` lists and the corresponding `PINGROUP()` row.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8998.c`
- Purpose: `msm8998` TLMM description, structurally similar to `msm8996` but split across hardware regions and with an extra dedicated `UFS_RESET` pin block.
- Important symbols/config: base regions `NORTH 0x500000`, `WEST 0x100000`, `EAST 0x900000`; `PINGROUP(id, base, ...)` computes per-pin register addresses from the selected tile base; `SDC_QDSD_PINGROUP()` handles SDC2 fixed pins; `UFS_RESET()` defines a non-GPIO pad with its own control/data registers.
- Data model: `msm8998_pins` covers GPIO `0..149`, SDC2 pins `150..152`, and `UFS_RESET` `153`. `enum msm8998_functions`, `msm8998_functions[]`, and `msm8998_groups[]` define mux IDs and per-pin alternatives; many groups use `_` placeholders to preserve mux slot positions.
- Dependencies/integration: uses the same `pinctrl-msm.h` core and binds to `qcom,msm8998-pinctrl`. `msm8998_pinctrl` passes pin/function/group counts and wakeirq data to `msm_pinctrl_probe()`.
- Wake/ABI relevance: `msm8998_mpm_map[]` defines wake-capable GPIO routing; region base constants and fixed offsets for SDC/UFS are ABI-relevant to the driver’s MMIO programming.
- Risks/study notes: three register regions make pin-location mistakes easier than on single-base SoCs. There is extensive aliasing between serial, audio, debug, and display functions, so the `*_groups[]` arrays are the quickest way to answer “where can function X live?” while `msm8998_groups[]` answers “what else conflicts on that pin?”

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8x74.c`
- Purpose: Older Qualcomm pinctrl driver for the MSM8x74/MSM8974 family, describing GPIOs plus dedicated SDC and HSIC pads.
- Important symbols/config: `PINGROUP()` is smaller here: 8 mux slots, register stride `0x10`, and `intr_target_kpss_val = 4`. `SDC_PINGROUP()` models fixed SD pins; `HSIC_PINGROUP()` is special, exposing only `gpio` and `hsic_ctl` with mux bit `25`.
- Data model: `msm8x74_pins` contains GPIO `0..145` plus SDC1/SDC2/HSIC pins `146..153`; `NUM_GPIO_PINGROUPS` is `146`, so only GPIO pads are counted as gpios. The enum and function/group tables cover BLSP, MI2S, HDMI/eDP, GRFC, WLAN/BT/FM, and HSIC.
- Dependencies/integration: shared `pinctrl-msm.h`, DT compatible `qcom,msm8974-pinctrl`, and common `msm_pinctrl_probe()`. Registration is standard platform-driver plus `arch_initcall`.
- Wake/ABI relevance: `msm8x74_mpm_map[]` maps wake GPIOs to MPM lines; dedicated SDC/HSIC register offsets (`0x2044`, `0x2048`, `0x2050`, `0x2054`) are fixed hardware programming details.
- Risks/study notes: the in-file `TODO` explicitly says the mux coverage is incomplete, so this file is not a full SoC function inventory. That makes absence-of-function conclusions unsafe. Also note the filename vs compatible mismatch: code file is `msm8x74`, DT string is `msm8974`, which is intentional naming history to remember when tracing bindings.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcm2290.c`
- Purpose: TLMM description for `qcm2290`, adding explicit extended-GPIO support on top of the usual Qualcomm mux/IRQ tables.
- Important symbols/config: `PINGROUP()` includes `egpio_enable = 12` and `egpio_present = 11`; `qcm2290_pinctrl.egpio_func = 9` marks mux slot 9 as the `egpio` function. `SDC_QDSD_PINGROUP()` models SDC1/SDC2 dedicated pins; `UFS_RESET()` exists as a helper but is not used in the visible group table.
- Data model: `qcm2290_pins` covers GPIO `0..126` plus SDC pins `127..133`; `ngpios = 127`. The indexed `qcm2290_groups[]` comment explains that dummy groups preserve 1:1 index alignment with pin descriptors, which matters for the common core.
- Dependencies/integration: uses `pinctrl-msm.h`, binds to `qcom,qcm2290-tlmm`, and passes `qcm2290_functions`, `qcm2290_groups`, and `qcm2290_mpm_map` into `msm_pinctrl_probe()`.
- Wake/ABI relevance: `qcm2290_mpm_map[]` is the wake routing table; fixed control offsets for SDC1/SDC2 (`0x84000`, `0x84004`, `0x86000`) and published group names form the externally consumed hardware contract.
- Risks/study notes: this file mixes ordinary GPIO muxing with “fake” egpio-capable pads, so understanding pin availability requires checking both the mux table and whether the pin is in `egpio_groups[]`. The heavy use of dummy `_` slots means the mux-slot index is significant even when many alternatives are absent.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs404.c`
- Purpose: `qcs404` TLMM driver with tile-aware pin banks (`north`, `south`, `east`) and a broad mux matrix spanning BLSP, RGB/LCD, HDMI, RGMII, audio, and debug pins.
- Important symbols/config: `qcs404_tiles[]` plus `.tile` in `PINGROUP()`/`SDC_QDSD_PINGROUP()` identify the hardware sub-bank for each pin. The GPIO register layout uses `0x1000 * id` addressing and `intr_target_kpss_val = 4`. Dedicated SDC pins live on the `SOUTH` tile.
- Data model: `qcs404_pins` exposes GPIO `0..119` plus SDC pins `120..126`; `ngpios = 120`. `qcs404_functions[]` is extensive; `qcs404_groups[]` uses indexed initializers and dummy rows to keep group indices aligned with pin IDs.
- Dependencies/integration: shared `pinctrl-msm.h`, standard `msm_pinctrl_probe()`, DT compatible `qcom,qcs404-pinctrl`, and `.tiles/.ntiles` in `qcs404_pinctrl` so the core can understand bank partitioning.
- ABI/integration role: tile names, pin names, function group names, and fixed SDC offsets (`0xc2000`, `0xc3000`) are part of the effective DT/kernel interface. There is no visible wakeirq map here, unlike some other Qualcomm files.
- Risks/study notes: several visible group arrays contain repeated pin names (`gpio_groups[]`, `i2s_1_groups[]`, `i2s_4_groups[]`), which may be intentional aliasing but are worth validating when debugging mux exposure. Because multiple subsystems share the same pins, the indexed `qcs404_groups[]` table is the best single source for conflict analysis.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs615.c`
- Purpose: Newer 2024 `qcs615` TLMM driver with tile-aware banks, dedicated UFS/SDC pads, and explicit PDC wakeirq mapping plus a wake-edge erratum flag.
- Important symbols/config: tiles are `south/east/west`; `PINGROUP()` uses `intr_target_kpss_val = 3`. `SDC_QDSD_PINGROUP()` takes a tile parameter, and `UFS_RESET()` hardcodes the `WEST` tile. `qcs615_tlmm.wakeirq_dual_edge_errata = true` is a notable SoC-specific behavioral flag.
- Data model: `qcs615_pins` contains GPIO `0..122`, `UFS_RESET` `123`, and SDC pins `124..130`; `ngpios = 124`. Functions cover QUP, QSPI, RGMII, UIM, MI2S, MDP/DP/eDP, test/debug, and Qualcomm-specific signals like `qlink_*`.
- Dependencies/integration: common `pinctrl-msm.h` core, DT compatible `qcom,qcs615-tlmm`, and `msm_pinctrl_probe()`. `.tiles` and `.wakeirq_map` are both populated in `qcs615_tlmm`.
- Wake/ABI relevance: `qcs615_pdc_map[]` maps GPIOs to PDC wake interrupts rather than MPM; that table and the dual-edge errata flag directly affect suspend/wake behavior. Fixed offsets for UFS (`0x9f000`) and SDC (`0x9a000`, `0x98000`) are hardware-programming constants.
- Risks/study notes: tile assignment matters here because identical pin numbering logic is split across different physical banks. Many functions are shared across sparse sets of pins (`phase_flag`, `qdss_gpio`, `atest_usb`, `gp_pdm`), so debugging a board pin requires checking both the function’s group list and the per-pin `qcs615_groups[]` row.
