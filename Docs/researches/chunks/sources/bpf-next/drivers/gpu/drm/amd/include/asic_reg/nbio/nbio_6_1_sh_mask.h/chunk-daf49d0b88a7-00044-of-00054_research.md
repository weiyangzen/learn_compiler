## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for DWC E12MP PCIe/PHY blocks and nearby NBIO lane/fifo control blocks. There is no executable logic here; consumers use these symbols to pack, mask, extract, and update hardware register fields.

Important symbol groups visible:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN*_*`: repeated 16-bit memory/register data fields. Most expose a single `DATA` field at shift `0x0` with mask `0xFFFFL`.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_*`: common PHY control and PLL override fields, including `PHY_FUNC_RST`, `MPLLA/MPLLB_BW_OVRD_*`, SSC range/fracn/clock-select controls, and override enable bits.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_PCS_XF_*`: lane PCS TX/RX input, output, and override fields. These describe request/ack/reset handshakes, rate/width/pstate/lpd fields, MPLL selection, DETRX, adaptation controls, and RX equalization/adaptation values.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_FSM_*`: lane FSM override/status and “fast” calibration/adaptation flags, including FSM jump controls, state/status monitor bits, and fast RX/TX calibration bypass/status flags.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_AON_*`: always-on lane analog/adaptation status and calibration fields, including IDAC/VDAC offsets, phase adjustment, coarse tune, RX adaptation values, DFE taps, slicer control, and common calibration status.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_IRQ_CTL_*`: RX-related IRQ status, clear, and mask bits for reset, request, rate, pstate, and adaptation events.
- `KPFIFO2_*`: KP FIFO register fields for hardware revision, per-lane FIFO control, and PHY soft reset. Per-lane FIFO controls expose `LinkID`, read-pointer offset, FIFO depth, bypass/init/standalone bits, and hardware debug bits.
- `KPNP_SNPS2_KPNP_*`: KPNP/Synopsys PHY metadata and lane controls, including hardware version, PHY info, lane range, TX/RX lane request/status, PMA controls, PHY/lane soft reset, and reset behavior.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_DIG_*`: another PHY instance/block (`X4_3`) with supervisor digital registers for ID code, refclk override, MPLLA/MPLLB override and ASIC inputs, RTUNE/resistance handshake, analog override outputs, MPLL power/control/status/timing thresholds, and SSC phase/frequency controls.
- The chunk ends mid-definition at `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB2`, so this is not a complete view of the file.

Dependencies are purely preprocessor-level. The header is intended to be included by AMDGPU/NBIO code that already knows the register addresses, access macros, and read/write conventions. This file supplies field layout metadata only; it does not define register offsets, accessor functions, types, or synchronization rules in this visible chunk.

Integration role: these constants form the ABI-like contract between driver code and ASIC register layout. Driver code can combine `*_MASK` and `*_SHIFT` values to read status bits, program PLL/PHY settings, issue/reset lane requests, mask/clear IRQs, and configure FIFO/lane behavior. Because the names encode hardware blocks, instances, and fields, they also serve as searchable documentation for low-level bring-up and diagnostics.

Risks and cautions:

- Most fields are hardware-control bits. Incorrect writes to reset, override, PLL, calibration, RTUNE, or lane request fields can disrupt PCIe/PHY operation.
- Reserved masks are defined, but visible code does not show write policy. Callers should avoid setting reserved bits unless hardware documentation explicitly requires preserving read values.
- Some fields are 16-bit PHY register fields while KPFIFO/KPNP fields are 32-bit masks; consumers must use the correct register width and accessor path.
- Many repeated macros differ only by lane/block/index. Copy-paste errors in callers can silently target the wrong lane, PLL, or PHY instance.
- This header appears generated; manual edits would be high risk and may be overwritten by register-generation tooling.

Study notes: read this as a bitfield map, not an algorithm. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For any call site, identify the register address from the paired offset header, then use these masks/shifts to understand which bits are being tested or programmed. Focus especially on override-enable fields, request/ack handshakes, reset bits, and status masks, because those indicate driver sequencing requirements around PHY power, calibration, and lane bring-up.
