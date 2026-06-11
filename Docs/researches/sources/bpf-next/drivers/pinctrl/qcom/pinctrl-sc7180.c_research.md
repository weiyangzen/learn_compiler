# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7180.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7180.c`
- Purpose: Qualcomm SC7180 TLMM driver with tile-aware register topology, OF probing, runtime PM hooks, and wakeirq errata annotation.
- Important symbols/configuration:
  - `sc7180_tiles[]` and the `enum { NORTH, SOUTH, WEST }` define tile names; each `PINGROUP` stores a `.tile`.
  - `PINGROUP` includes the tile parameter, unlike the simpler monolithic TLMM files.
  - `sc7180_pins` exposes GPIOs `0..118`, `UFS_RESET`, `SDC1_*`, and `SDC2_*`; `ngpios = 120`.
  - `sc7180_pinctrl.tiles`, `.ntiles`, and `.wakeirq_dual_edge_errata = true` are the standout SoC-level configuration knobs.
  - Driver `.pm = &msm_pinctrl_dev_pm_ops` explicitly wires common power-management ops.
- Dependencies: `pinctrl-msm.h` common core, OF match `qcom,sc7180-pinctrl`, PM ops from the common layer.
- Integration role: encodes SC7180’s partitioned TLMM register space and special wake IRQ behavior so the common driver can route operations per tile and apply errata handling.
- Risks:
  - Tile assignment is a critical correctness field; a wrong `NORTH/SOUTH/WEST` value would point register accesses at the wrong MMIO bank.
  - The function namespace includes unusual names such as `_V_GPIO`, `_V_PPS_IN`, `_V_PPS_OUT` and mixed-case `PLL_BIST`, which are easy to mishandle in refactors.
  - `qdss_groups` is a large positional list alternating many GPIOs; its structure is not self-validating.
- Study notes: this is the best example in the set for studying non-uniform TLMM layout and how the MSM pinctrl core supports per-tile addressing plus wakeirq errata flags.
