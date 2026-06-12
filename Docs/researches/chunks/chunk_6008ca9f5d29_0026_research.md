# Chunk Research: chunk_6008ca9f5d29_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 61690-64106

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains only preprocessor constants and grouping comments: 2,153 `#define` lines across 247 visible register/comment groups in the requested range. There are no functions, types, variables, include directives, conditionals, loops, or executable statements.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`, exposing only its two mask definitions. It then covers the tail of the `X4_0` raw-lane digital PHY controls, several PCIe PCS/LCU/KPFIFO/KPNP/PCS core blocks, the PCIe x16 gasket lane coefficient blocks, and the beginning of the `X4_1` PHY supervisor digital block. The range ends inside `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, after the first three shift definitions.

## APIs And Data Contract

The exposed API is a generated macro namespace consumed by AMD register helper code. Symbol names follow the standard shift/mask contract:

- `REGISTER__FIELD__SHIFT`: low-bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

This file supplies bitfield layout metadata only. It does not define MMIO addresses, register accessors, reset sequencing, polling behavior, or field access semantics. Consumers are expected to combine these constants with companion NBIO address headers and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_FIELD`, `REG_GET_FIELD`, or similar AMDGPU register macros.

Major visible register families include:

- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_*` fields for PHY always-on lane status/control: power-up completion, RX adaptation values, fast calibration flags, slicer controls, common-calibration status, and generic adaptation control words.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_IRQ_CTL_*` fields for RX reset/request/rate/pstate/adaptation interrupts, interrupt clear bits, and IRQ masking.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, and `DIG_RX_CTL_*` fields for PMA lane/supervisor/TX/RX override paths, RTUNE control, TX/RX FSM controls, clock controls, LOS masking, data-enable override, and adaptation/off-cancel status.
- `DXIO_*`, `PCS_LANEGRP*_MAPPING`, `MAC_CAPABILITIES*`, `PCS_CAPABILITIES`, `PCS_APERTURE*`, `DXIO_CFG_SOFT_RESET`, `KPX_*`, and `PCS_*SOFT_RESET` fields in the `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir` address block.
- `KPFIFO0_*` fields for primary TX FIFO high-speed connection ID and per-lane FIFO controls.
- `KPNP_SNPS0_*` fields for PHY hardware version/info, lane identity, lane request control/status, PMA control, PHY/lane soft reset, and register reset control.
- `PCS_PCIEX16_*` fields for PCIe x16 PCS identity, global controls, per-lane controls, and global status/control registers in the PCS core.
- `PCS_GLOBAL_CONTROL*`, `PCS_STATUS1`, `PCS_LANE*_CNTRL1`, and `PCS_LANE*_COEFF{1,2,3}` fields for the PCIe x16 gasket PCS block, including repeated lane 0-15 coefficient layout.
- `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_*` fields for the next PHY supervisor digital block: ID code, refclock overrides, MPLLA/MPLLB override inputs, supervisor overrides, level overrides, ASIC input mirrors, analog PLL override outputs, RTUNE override output, RX termination, analog status, and the start of MPLLA power-control calibration/override fields.

The constants are compile-time hardware ABI. Token spelling and mask/shift values must match the generated register specification; wrong values can silently compose reads/writes against the wrong bits while still compiling.

## Control Flow

There is no local control flow. Runtime behavior is supplied by driver code that includes this header. The implied external flow is:

1. A NBIO/DXIO/PCS/PHY driver path selects a register address from a companion register-offset header.
2. A register helper expands a register/field token into this chunk's `__SHIFT` and `_MASK` constants.
3. The helper composes, extracts, or read-modify-writes the bitfield.
4. The hardware observes changes in PHY calibration, RX/TX state, interrupt state, PCS reset, lane mapping, FIFO, KPNP, or PCIe x16 PCS/gasket state.

This chunk does not encode ordering constraints, lock requirements, delays, reset completion waits, interrupt acknowledgement rules, or field read/write permissions.

## State And Semantics

The state represented here is hardware register layout, not software storage.

The initial `X4_0_RAWLANEX` section describes a PCIe PHY lane's always-on and digital control/status state. RX adaptation fields expose ATT/VGA/CTLE/DFE tap results, adaptation completion, fast calibration bypass/acceleration flags, even/odd slicer controls, lane common-calibration status, and opaque `ADPT_CTL_0` through `ADPT_CTL_7` 16-bit control words. The adjacent IRQ section exposes individual interrupt latch/status bits and clear bits for RX reset, request, rate, pstate, adaptation request, and adaptation disable events, plus an aggregate IRQ mask with one bit per event.

The PMA/XF and TX/RX control fields describe override and handshake state crossing between digital control and analog PMA logic. Visible fields include lane/reset/request/rate/pstate/adaptation override inputs and outputs, supervisor request/acknowledge state, TX/RX PMA control bits, RTUNE request/acknowledge controls, TX FSM reset/output enable/rate state, RX FSM reset/power/rate/adaptation state, LOS masks, data-enable override, off-cancellation status, and adaptation continuation status.

The PCS prime, LCU, KPFIFO, and KPNP blocks describe link and lane plumbing. Visible state includes DXIO hardware ID and linkage registers, lane-group mappings, MAC/PCS capability and aperture fields, broad soft-reset controls for DXIO/KPX/PMA/PCS/lane data paths, primary TX FIFO per-lane pointer/control fields, KPNP hardware version and PHY info, lane request/acknowledge/status fields, PMA power/rate/pstate controls, and PHY/lane/register reset controls.

The `PCS_PCIEX16_*` PCS core block describes identity, global control, per-lane control, and status/configuration fields for up to 16 lanes. The repeated lane controls and gasket lane coefficient groups indicate a generated schema intended to keep lane 0-15 field names structurally identical. Coefficient registers expose per-lane tuning fields in `COEFF1`, `COEFF2`, and `COEFF3` groups, while `PCS_GLOBAL_CONTROL17` through `PCS_GLOBAL_CONTROL30` and `PCS_STATUS1` carry shared PCS/gasket controls and status.

The final `X4_1_SUP_DIG` section begins the next PHY instance/supervisor namespace. It includes ID code constants, refclock override controls, MPLLA/MPLLB divider and PLL override inputs, supervisor override in/out controls, voltage level controls, ASIC input mirrors for PLL/refclock/supervisor state, analog override outputs for MPLLA/MPLLB, RTUNE override controls, RX termination value, analog comparator status, MPLLA calibration control, and the first shift fields of MPLLA power-control override.

## Dependencies

This chunk depends on the rest of `nbio_6_1_sh_mask.h` for header guards, licensing, generated context, earlier/later portions of split register groups, and adjacent PHY instance definitions. It also depends on companion `nbio_6_1` address/offset headers to map register tokens to actual MMIO offsets or indirect indices.

Visible address-block comments identify these hardware namespaces:

- `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir`
- `nbio_lcu_kpfifo_kpfifo0_kpfifo_dir`
- `nbio_lcu_kpnp_kpnp0_kpnp_dir`
- `nbio_pipe_pcs_pcs_core0_dir`
- `nbio_pipe_pcs_pcs_pciex16_gaskt_pcs_pciex16_gaskt_dir`
- `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns1_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`

The first visible macros continue an address block and register group opened before this range. The final visible macros open a register group whose remaining fields continue after this range.

## Risks And Edge Cases

- The chunk boundaries split register groups. Lines 61690-61691 are only masks for `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`; its comment and shift definitions are before this chunk. Lines 64103-64106 include only the comment and first three shifts for `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`; the remaining shifts and all masks are after this chunk.
- Generated repetition is dense. Lane 0-15 controls and coefficient groups, repeated soft-reset fields, and mirrored MPLLA/MPLLB or X4_0/X4_1 PHY names can be mistyped while still producing valid-looking symbols for the wrong lane, PLL, or instance.
- The header does not describe whether a field is read-only, write-only, sticky, write-one-to-clear, self-clearing, or reserved-for-zero. Names like `*_IRQ_CLR`, `*_SOFT_RESET`, `*_OVRD`, `*_DONE`, and `*_STATUS` imply different access rules that must be verified in runtime code or hardware documentation.
- Reset, clock, PLL, PMA, RTUNE, RX adaptation, FIFO, lane request, and PCS coefficient fields likely have sequencing constraints. Treating these macros as independent toggles can produce failed link training, stale status, missed interrupts, or invalid PHY calibration.
- Many values are 16-bit masks with an `L` suffix, but several PCS/global fields use wider masks. Consumers must rely on the exact mask width instead of assuming all fields fit a halfword.
- Reserved-bit masks are exposed as normal symbols. Driver code should avoid writing reserved fields unless a documented helper preserves existing values.
- This generated header provides no validation that masks are contiguous, match their shifts, or agree with the hardware XML/specification that produced them.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the full `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL` group, including the register comment and shift definitions.
- Earlier chunks are needed for the address-block context and preceding `X4_0_RAWLANEX` PHY registers before `RTUNE_TXUP_VAL`.
- The next chunk is needed for the rest of `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, including additional shift fields and all masks.
- Companion NBIO 6.1 address headers are needed to resolve the visible register names to offsets/indices.
- Runtime consumers outside this slice define programming order for PHY initialization, RX adaptation, interrupt clear/mask handling, PMA override handshakes, KPFIFO/KPNP lane requests, PCS soft resets, PCIe x16 lane coefficients, and MPLLA/MPLLB calibration.
- The generated source specification is not visible here, so semantic meaning beyond field names and bit positions remains externally defined.
