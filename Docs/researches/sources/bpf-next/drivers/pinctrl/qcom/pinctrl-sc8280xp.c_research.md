# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8280xp.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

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
