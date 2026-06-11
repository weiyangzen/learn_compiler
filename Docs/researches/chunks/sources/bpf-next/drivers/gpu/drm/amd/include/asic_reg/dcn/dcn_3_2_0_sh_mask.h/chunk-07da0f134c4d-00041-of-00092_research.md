## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated AMD DCN 3.2.0 register bitfield mask/shift header. It defines C preprocessor constants for C20 PHY CR1 lane register fields, mostly for lane 1 RX analog/control tail fields and a large block of lane 2 TX/RX PHY control, status, override, calibration, adaptation, DCC, CDR, VCO, LBERT, FIFO, and power-state registers.

Important symbols are uniformly named as:

- `C20_PHY_CR1_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `C20_PHY_CR1_<BLOCK>_<REGISTER>__<FIELD>_MASK`

The visible values describe 16-bit register layouts using hexadecimal shifts and masks with `L` suffixes. Most registers expose paired normal and override-enable fields, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or status plus status override enable. This pattern appears across TX ASIC overrides, RX ASIC overrides, analog transfer controls, termination-code overrides, and equalization overrides.

Major visible register groups:

- Lane 1 RX analog fields: IQC bypass/data controls, RX calibration DAC enable, loopback control, AFE update, DFE/bypass/phase sample selection, termination-code override, RX status in/out, and RX analog CREG00-CREG11.
- Lane 2 ASIC lane/TX/RX interface fields: lane loopback and transceiver mode, TX/RX reset/invert/data/req/LPD/PSTATE/rate/width overrides, ASIC input/output mirrors, and misc override bytes.
- Lane 2 TX power and calibration: TX PSTATE `P0`, `P0S`, `P1`, `P2`; power-up timing registers; TX control/status; TX DCC offset/status; stat counters; clock alignment; LBERT pattern/test registers; FIFO; analog TX override/status/equalization/CREG fields.
- Lane 2 RX power and adaptation: RX PSTATE `P0`, `P0S`, `P1`, `P2`; RX power-up timing; RX control/status; VCO calibration control/time/status; LBERT error/control; CDR/DPLL controls; adaptation config/status for ATT/VGA/CTLE/DFE taps; slicer and VDAC offset registers.

Dependencies are purely preprocessor-level: this header provides constants consumed by AMDGPU DCN driver code, likely through register access helpers/macros that combine register addresses from companion headers with these masks/shifts. No functions, types, includes, or runtime logic are visible in this chunk.

Integration role: this file is ABI/hardware-interface critical. Driver code can use these constants to pack, unpack, poll, or override PHY register fields without hard-coding bit positions. Correctness depends on the masks matching the hardware specification exactly.

Risks and caveats:

- The chunk starts mid-symbol and ends mid-definition, so the full file context, include guards, and final macro are not visible.
- Any typo in a mask/shift changes hardware programming behavior; these constants should be treated as generated source, not hand-edited casually.
- Reserved fields are explicitly masked throughout; writes should avoid unintentionally modifying reserved bits.
- Some naming looks inconsistent in visible text, e.g. `RX_P0_ANA_BLEEDER_EN` appears inside `RX_PSTATE_P2`, but without full source/spec this should only be flagged as something to verify, not assumed wrong.
- Many fields are self-clearing or have `*_SELF_CLEAR_DISABLE`; callers need to respect pulse/clear semantics when writing them.

Study notes: read this as a register map, not business logic. The useful approach is to group constants by lane, direction, and subsystem: lane 2 TX power-up and analog override flow, lane 2 RX CDR/VCO/adaptation flow, and status readback fields. When tracing driver behavior, search for exact register base names such as `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_`, `LANE2_DIG_TX_PWRCTL_TX_PSTATE_`, or `LANE2_DIG_ASIC_RX_OVRD_IN_` to find the code paths that program these bitfields.
