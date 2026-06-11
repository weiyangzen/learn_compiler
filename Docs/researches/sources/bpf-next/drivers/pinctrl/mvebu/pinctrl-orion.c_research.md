# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-orion.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-orion.c`
- Purpose: Orion-family pinctrl front-end for SoCs whose last four MPP pins live in a separate high-offset register instead of the contiguous main MPP block.
- Important symbols: globals `mpp_base` and `high_mpp_base`, custom control ops `orion_mpp_ctrl_get/set()`, variant enum (`V_5181`, `V_5182`, `V_5281`), `orion_mpp_modes[]`, one unnamed control over pins 0..19, and per-SoC `mvebu_pinctrl_soc_info` objects.
- Dependencies/config: probe maps two MMIO resources rather than using the common simple-MMIO helper; OF compatibles select prebuilt `soc_info` objects.
- Integration role: custom accessor hides the split-register layout so the generic MVEBU core can still treat the block as a linear MPP space.
- Risks: `mpp_base` and `high_mpp_base` are global singletons; `orion_mpp_ctrl_get/set()` ignore their `data` parameter and rely entirely on globals; correctness of GPIO availability is variant-dependent and encoded separately from the shared mode table.
- Study notes: good example of adapting awkward register topology with a tiny custom get/set shim instead of changing the shared core.
