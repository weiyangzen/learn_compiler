## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD NBIO 6.1 GPU hardware blocks. It contains only preprocessor constants, mapping named hardware register fields to bit positions and masks for driver read/modify/write operations.

Important visible symbol families:

- `DWC_E12MP_PHY_X4_NS_X4_1_*`: Synopsys/DWC E12MP x4 PHY instance 1 register fields.
  - Large repeated `RAWCMNX_DIG_MEM_CMN5/CMN6_B*_R*__DATA` entries expose 16-bit data fields with `SHIFT 0x0` and `MASK 0xFFFFL`.
  - `RAWCMNX_DIG_CMN_CTL` defines `PHY_FUNC_RST`.
  - `MPLLA/MPLLB_*` groups define PLL bandwidth, spread-spectrum clocking, override enable, divider, and calibration fields.
  - `RAWLANEX_DIG_PCS_XF_TX/RX_*` covers PCS transmit/receive request, reset, rate, width, pstate, ACK, DETRX, adaptation, and override fields.
  - `RAWLANEX_DIG_FSM_*` exposes FSM override/status and fast calibration flags.
  - `RAWLANEX_DIG_AON_*` covers always-on analog/RX adaptation state: IDAC/VDAC offsets, phase adjust, coarse tune, RTUNE, adaptation values, lane calibration status, and fast flags.
  - `RAWLANEX_DIG_IRQ_CTL_*` defines RX reset/request/rate/pstate/adaptation IRQ status, clear, and mask bits.
  - `RAWLANEX_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*` expose PMA lane/MPLL override, soft request/ack paths, TX clock/FSM controls, RX LOS masking, and adaptation-continuation status.

- `KPFIFO1_*`: KPFIFO primary TX FIFO and PCS/PMA reset fields.
  - `KPFIFO1_PRI_TX_FIFO_HSCID` exposes hardware revision/minor/major version fields.
  - `KPFIFO1_PRI_TX_FIFO_CONTROL_LANE_0..3` repeat per-lane fields: `LinkID`, `FIFORdPtrOffset`, `FIFODepth`, bypass/init/standalone flags, and debug bits.
  - `KPFIFO1_PCS_PMA_SOFT_RESET` exposes `KPFIFO_PHY_soft_ResetPhy`.

- `KPNP_SNPS1_*`: KPNP PHY/node control fields.
  - Hardware version and PHY info fields include revision, version, technology, type, and vendor ID.
  - Lane request/status fields expose TX/RX request and ACK bits for lanes 0 through 3.
  - PMA controls include reference pad selection, per-lane TX/RX disable, RX VREF, TX VBOOST, staggering configuration, PHY/lane soft resets, and register-reset behavior.

- `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_*`: PHY instance 2 supervisor/common digital register fields.
  - ID code, refclk override, MPLLA/MPLLB override/ASIC input, divider, bandwidth, SSC, supervisor request/ack, level override, analog PLL output, RTUNE, RX termination, analog status, and MPLL power/calibration timing fields.
  - The chunk ends mid-define at `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_MPLL_OVRD__DTB_SEL_MAS`, so this is not a complete file view.

Dependencies and integration role:

- This header has no functions, structs, or includes in the visible chunk; it provides macro constants consumed by AMDGPU/NBIO register access code elsewhere.
- It likely pairs with address/register-offset headers: this file supplies field masks and shifts, not register addresses.
- These constants are ABI/binary-tooling relevant because they encode the hardware-visible register layout. Incorrect masks or shifts would make driver MMIO/indirect register programming touch the wrong bits.

Risks:

- Very large generated-style macro surface with no type safety; misuse of a mask with the wrong register name would compile cleanly.
- Many fields are 16-bit PHY register layouts, while KPFIFO/KPNP fields use 32-bit masks. Callers must match access width and register block.
- Reserved bit masks are defined but should generally not be written as set bits unless the hardware programming sequence explicitly requires it.
- Repeated per-lane/per-bank definitions are easy to copy-paste incorrectly.
- The provided chunk starts and ends mid-file, so header guards, includes, earlier address blocks, and trailing definitions are unavailable here.
