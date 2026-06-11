## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated register-bitfield header for DCN 3.0.0 display hardware. It contains only preprocessor constants, mainly `__SHIFT` and `__MASK` macros, and serves as the bit-layout contract for MMIO register programming in the AMD DRM display stack. The visible portion covers DMCU/DMU interrupt control and status, DisplayPort RX interrupt routing, display GPU timer registers, and a large chained display interrupt-status bitmap.

Important symbols and layout:
- Naming is systematic: `REGISTER__FIELD__SHIFT` gives bit position; `REGISTER__FIELD__MASK` gives the bitmask. This is the main interface exposed by the file.
- Many interrupt status registers define paired `..._OCCURRED` and `..._CLEAR` fields with the same shift/mask, implying write-1-to-clear or shared status/control semantics at the register bit level.
- `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `..._CONTINUE`, and `..._2` enumerate DMCU-visible events such as ABM ready/update interrupts, DCPG IHC power up/down events across multiple domains, VBLANK/VSYNC-related events, OTG timing updates, and DCIO DPCS link events.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, and corresponding `_1`, `_CONTINUE`, `_2` variants configure whether events are routed to host or microcontroller.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*` selects XIRQ routing for the same interrupt sources, showing a second level of delivery configuration beyond simple enable bits.
- `DMCU_PERFMON_INTERRUPT_STATUS[1-5]` plus matching enable/XIRQ-select registers expose perfmon interrupts for DMU, DIO, DCCG, HUBP/HUBBUB, DPP, WB, MPC, OPP, OPTC, HDA, DSC, and MMHUBBUB blocks.
- `DMCU_DPRX_INTERRUPT_STATUS1` and matching UC/XIRQ routing registers expose DisplayPort receiver/AUX/DPHY events such as MSA/SDP receipt, VBID toggles, training/symbol/disparity/test-pattern errors, AUX/I2C/CPU interrupts, and message timeouts.
- `DC_GPU_TIMER_*` registers define packed per-display timing start positions and a readable timer selector.
- `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE*` form a long continuation chain of 32-bit status words covering underflow, HPD/RX/AUX, OTG IHC events, DMCU signals, writeback overflow, perfmon interrupts, IHC power transitions, HUBP VBLANK/VLINE/FLIP, audio endpoint events, DPCS IHC errors, and DDC/I2C events.

Dependencies and integration role:
- This header is compile-time metadata only; it depends on consumer code elsewhere to combine masks/shifts with register reads/writes.
- It is tightly coupled to companion register-address headers and the exact DCN 3.0.0 hardware programming model.
- The macros are effectively ABI-level definitions between the kernel driver and hardware/firmware blocks like DMCU, ABM, DCPG, DPRX, OTG, HUBP, DPP, and AUX/DDC logic.

Risks and study notes:
- This is version-specific. Using these masks with a different ASIC generation would silently target wrong bits.
- The continuation-register pattern (`...CONTINUE`, `...CONTINUE2`, etc.) is important: interrupt coverage spans many 32-bit words, so handlers must walk the full chain rather than assume one status register.
- Repeated field families across host-enable, UC-enable, XIRQ-select, status, and counter registers make it useful to study by signal family rather than by raw register order.
- The chunk ends mid-definition at `DISP_INTERRUPT_STATUS_CONTINUE21__DISP_INTERRUPT_STATUS_CONTINUE22_MAS`, so the visible file portion is incomplete.
