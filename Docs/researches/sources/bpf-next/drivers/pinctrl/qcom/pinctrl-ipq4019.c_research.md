# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq4019.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq4019.c`
- Purpose: QCA/Qualcomm IPQ4019 pinctrl driver for a networking SoC. It describes 100 GPIOs and a mux matrix centered on Ethernet, Wi-Fi, QPIC, BLSP, LEDs, and audio.
- Important symbols/configuration: `qca_mux_*` enum and `QCA_PIN_FUNCTION(...)` macros are QCA-specific rather than MSM/APQ-style. `PINGROUP()` exposes 15 function slots and additionally sets `.od_bit = 12`, indicating explicit open-drain support in the register layout. `ipq4019_pinctrl.pull_no_keeper = true` is a visible hardware capability flag.
- Dependencies: Linux driver scaffolding and `pinctrl-msm.h`, reused here for QCA TLMM-style data structures and probing.
- Integration role: Registers `qcom,ipq4019-pinctrl`; `ipq4019_pinctrl_probe()` passes the SoC descriptor to the shared probe routine.
- Risks: The pin map is highly multiplexed between networking and peripheral roles: RMII/RGMII/SDIO/QPIC/Wi-Fi/LED/audio often share the same pins. Large stretches of `ipq4019_groups[]` are `NA`, so manual auditing must distinguish truly unused pads from omitted features. Since this is all static table data, mistakes are likely runtime-only failures.
- Study notes: IPQ4019 is easier to read by function family than by pin number. Start with `rgmii`, `rmii`, `wifi0`, `wifi1`, `qpic`, and `sdio`, then check the matching `PINGROUP(...)` rows for shared pads such as GPIOs `52..63`, where storage, test mode, LEDs, and audio all collide.
