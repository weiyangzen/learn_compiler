## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated AMD DCN 4.1.0 register field header. It defines C preprocessor constants for register bitfield shifts and masks, mostly for DisplayPort/PHY control blocks under `DPCSSYS_CR3_*`. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbols are paired `__SHIFT` and `_MASK` macros, e.g. `DPCSSYS_CR3_LANE3_DIG_ASIC_TX_OVRD_IN_0__RATE__SHIFT` with `...__RATE_MASK`. These encode bit positions and masks for 16-bit register fields. Major visible groups include:

- Lane 2 analog TX/RX fields: `LANE2_ANA_TX_*`, `LANE2_ANA_RX_*`
- Lane 3 digital ASIC override/input/output fields: `LANE3_DIG_ASIC_*`
- Lane 3 TX power control and timing: `LANE3_DIG_TX_PWRCTL_*`
- Lane 3 RX statistic/match/counter controls: `LANE3_DIG_RX_STAT_*`
- Lane 3 digital-to-analog TX override/status fields: `LANE3_DIG_ANA_*`
- Lane 3 analog TX fields: `LANE3_ANA_TX_*`
- Common raw PHY/MPLL/AON controls: `RAWCMN_DIG_*`
- Raw lane 0 PCS/FSM controls: `RAWLANE0_DIG_PCS_XF_*`, `RAWLANE0_DIG_FSM_*`

Dependencies are implicit: other AMDGPU/DCN code likely includes this header alongside register address headers and uses these masks with register read/modify/write helpers. This file itself depends only on the C preprocessor.

Integration role: it is ABI/binary-tooling-relevant because these constants define exact hardware register layout. Driver code using incorrect masks or shifts can program PHY lanes, PLLs, calibration state machines, power states, loopback, RX adaptation, or test/ATE paths incorrectly.

Risks and study notes:

- Treat as generated hardware description, not hand-authored logic.
- Reserved and `NC*` fields are explicitly named; callers should avoid changing them unless hardware docs require it.
- Many override fields are paired as value plus enable, e.g. `*_OVRD_VAL` and `*_OVRD_EN`; setting a value without its enable likely has no effect.
- Several timing fields span multiple registers, such as `TX_VCM_HOLD_TIME_14_0` and `TX_VCM_HOLD_TIME_17_15`; callers must assemble/disassemble multi-register values carefully.
- The chunk begins and ends mid-file, so global guards, includes, earlier register groups, and following macros are not visible here.
