# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280.c`
- Purpose: Qualcomm SC7280 main TLMM driver with a very large static mux database, eGPIO support, wakeirq mapping, and DT probe wrapper.
- Important symbols/configuration:
  - `sc7280_pins` defines GPIOs `0..174`, then `UFS_RESET`, `SDC1_*`, and `SDC2_*`; `ngpios = 176`.
  - `PINGROUP` includes eGPIO bits, and `sc7280_pinctrl.egpio_func = 9` marks the last mux slot as eGPIO mode.
  - The mux namespace is broad: camera, QUP, display, MI2S, MSS GRFC, qlink, UIM, USB PHY, test/trace, and SDC4 alternate pins.
  - `sc7280_groups[]` contains many ordinary muxed GPIOs plus a large eGPIO-only tail (`gpio144..174`) where some pins also expose QDSS/CTI.
  - `sc7280_pdc_map[]` provides suspend wake routing for many GPIOs.
- Dependencies: `pinctrl-msm.h`, OF match `qcom,sc7280-pinctrl`, and common PM ops via `msm_pinctrl_dev_pm_ops`.
- Integration role: primary pinctrl description for SC7280 systems; DT pinctrl states and wakeup behavior depend on these tables being internally consistent.
- Risks:
  - High table density and many overlapping functions create synchronization risk across `enum sc7280_functions`, `*_groups[]`, `sc7280_functions[]`, and `sc7280_groups[]`.
  - eGPIO handling is embedded into the same per-pin tables as normal muxing; changing function-slot order would break `egpio_func = 9`.
  - Some groups are semantically overloaded, e.g. pins serving both QDSS and eGPIO, or shared display/SDC/QSPI alternatives, making board-level conflicts easy to express incorrectly in DT.
- Study notes: this file is a representative “full-size” modern Qualcomm TLMM description. It is especially useful for studying how optional dedicated pins (`UFS_RESET`, `SDC1_*`, `SDC2_*`) coexist with a large GPIO namespace and an eGPIO extension block.
