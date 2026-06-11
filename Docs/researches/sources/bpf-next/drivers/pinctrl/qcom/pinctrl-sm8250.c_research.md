# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250.c`
- Purpose: SM8250 TLMM driver with tiled GPIO banks and explicit eGPIO support. It defines the main SoC pinctrl state machine for normal GPIOs plus SDC/UFS special pads.
- Important symbols/config: `sm8250_tiles[]`, `PINGROUP`, `SDC_PINGROUP`, `UFS_RESET`, `sm8250_groups[]`, and `sm8250_pinctrl`. The macro includes `.egpio_enable`/`.egpio_present`, and the SoC data sets `.egpio_func = 9`, so mux slot ordering matters for eGPIO-capable pads.
- Dependencies: Linux platform/of/module APIs and the common Qualcomm core in `pinctrl-msm.h`.
- Integration role: binds to `qcom,sm8250-pinctrl`, exports three tile names, wakeirq routing, and eGPIO metadata to the shared MSM pinctrl implementation.
- Risks: there is a visible numbering inconsistency at the end of the pin table. `sm8250_pins[]` names pin 180 as `SDC2_CLK`, 181 as `SDC2_CMD`, 182 as `SDC2_DATA`, and 183 as `UFS_RESET`, but the auxiliary pin arrays declare `ufs_reset_pins[] = { 180 }`, `sdc2_clk_pins[] = { 181 }`, `sdc2_cmd_pins[] = { 182 }`, `sdc2_data_pins[] = { 183 }`, and `sm8250_groups[]` assigns group 180 to `UFS_RESET`. That mismatch is directly visible and is the highest-value thing to verify against hardware bindings or adjacent revisions. More generally, the qdss/eGPIO tables are dense and repetitive, so maintenance risk is high.
- Study notes: unlike older files, this one uses eGPIO-capable pads 146-179 as a distinct design concern; if behavior looks odd on high-numbered pads, check both the normal mux table and the eGPIO slot.
