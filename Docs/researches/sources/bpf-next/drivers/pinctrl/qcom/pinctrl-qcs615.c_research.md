# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs615.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs615.c`
- Purpose: Newer 2024 `qcs615` TLMM driver with tile-aware banks, dedicated UFS/SDC pads, and explicit PDC wakeirq mapping plus a wake-edge erratum flag.
- Important symbols/config: tiles are `south/east/west`; `PINGROUP()` uses `intr_target_kpss_val = 3`. `SDC_QDSD_PINGROUP()` takes a tile parameter, and `UFS_RESET()` hardcodes the `WEST` tile. `qcs615_tlmm.wakeirq_dual_edge_errata = true` is a notable SoC-specific behavioral flag.
- Data model: `qcs615_pins` contains GPIO `0..122`, `UFS_RESET` `123`, and SDC pins `124..130`; `ngpios = 124`. Functions cover QUP, QSPI, RGMII, UIM, MI2S, MDP/DP/eDP, test/debug, and Qualcomm-specific signals like `qlink_*`.
- Dependencies/integration: common `pinctrl-msm.h` core, DT compatible `qcom,qcs615-tlmm`, and `msm_pinctrl_probe()`. `.tiles` and `.wakeirq_map` are both populated in `qcs615_tlmm`.
- Wake/ABI relevance: `qcs615_pdc_map[]` maps GPIOs to PDC wake interrupts rather than MPM; that table and the dual-edge errata flag directly affect suspend/wake behavior. Fixed offsets for UFS (`0x9f000`) and SDC (`0x9a000`, `0x98000`) are hardware-programming constants.
- Risks/study notes: tile assignment matters here because identical pin numbering logic is split across different physical banks. Many functions are shared across sparse sets of pins (`phase_flag`, `qdss_gpio`, `atest_usb`, `gp_pdm`), so debugging a board pin requires checking both the function’s group list and the per-pin `qcs615_groups[]` row.
