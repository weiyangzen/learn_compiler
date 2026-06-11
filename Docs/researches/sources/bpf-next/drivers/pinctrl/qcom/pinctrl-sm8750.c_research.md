# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8750.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8750.c`
- Purpose: newest TLMM variant here, for `qcom,sm8750-tlmm`; it further scales the data model to 216 GPIOs plus special pins and adds newer display/test/wireless mux options.
- Important symbols: `PINGROUP` now carries 11 alternates plus GPIO (`.nfuncs = 12`), with the last slot explicitly commented as egpio mode; `sm8750_pins` covers GPIO `0..214`, then `UFS_RESET` and SDC2 pins; `sm8750_tlmm` sets `.ngpios = 216` and `.egpio_func = 11`.
- Configuration/data model: same interrupt wake bits as SM8650; special register offsets move again (`UFS_RESET(0xe2004, 0xe3000)`, SDC2 base `0xdb000`); new mux inventory includes `mdp_esync*`, `mdp_vsync5_out`, `wcn_sw`, `wcn_sw_ctrl`, and `tsense_pwm4`.
- Dependencies: still a pure data client of `pinctrl-msm.h` and the MSM pinctrl core; probe/registration logic is unchanged apart from the compatible string.
- Integration role: this file is the authoritative pin/function/wakeirq map for SM8750 DTs and reflects the largest pin-space and egpio exposure of the set, including egpio on low, mid, and high GPIO ranges.
- Risks: as with all these drivers, correctness is table-driven. Visible review candidates include duplicated `"gpio41"` in `cmu_rng_groups`, mixed multi-location assignments for functions like `uim1_*`, and a very large `egpio_groups` surface that depends on `egpio_func` staying aligned with the final mux slot.
- Study notes: SM8750 is the clearest example of the pattern’s growth: more pins, more alternates per pin, more special-purpose display and wireless muxes, and denser reuse of the same pads for QUP, SDC, UIM, and debug roles.
