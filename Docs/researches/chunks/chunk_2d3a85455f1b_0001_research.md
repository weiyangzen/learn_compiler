# Chunk Research: chunk_2d3a85455f1b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 1-2526

## Scope

This chunk is the opening slice of the generated NBIO 7.9.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_nbio_7_9_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover NBIF/BIF system decode registers, downstream/root-complex/endpoint PCIe control registers, PF indirect access registers, core BIF control and doorbell/RAS/BACO/ring-buffer registers, RCC device and EPF0 registers, strap registers for BIF, downstream ports, and endpoint functions, PF mailbox/HDP/partition controls, EPF0 PF/VF decode controls, and the beginning of the GDC address-to-SDP control block. The chunk ends inside `GDC0_A2S_CNTL_SW2`, after its shift definitions and before its mask definitions.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define bit positions. `_MASK` constants define the already-shifted bit mask for the same field.
- These names are intended for token-pasting users such as `REG_GET_FIELD(value, reg, field)` and `REG_SET_FIELD(value, reg, field, field_val)`, which expand to `reg__field_MASK` and `reg__field__SHIFT` style symbols.
- This header supplies field layout only. Register offsets are supplied by the matching `nbio_7_9_0_offset.h` header.
- Many full-width registers use a single field at shift `0` with mask `0xFFFFFFFFL`, including PCIE index/data windows and scratch/mailbox data words. Narrow control fields use masks such as `0x00000001L`, multi-bit fields such as `0x00000C00L`, and high-bit fields such as `0x80000000L`.

Major visible register families include:

- `aid_nbio_nbif0_bif_bx_SYSDEC`: BIF PCIe index/data windows, high-index bytes, SBIOS/BIOS/driver/firmware scratch registers, GFX MMIO register CAM address/remap entries, CAM enable and completion registers.
- `aid_nbio_nbif0_rcc_dwn_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus/cfg/strap registers, including hidden-register decode enables, FLR extension, immediate PMI disable, extended tag override, and MSI/memory/clock straps.
- `aid_nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream-port error, RX, link-speed/link-control, multifunction strap, and LTR message fields.
- `aid_nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint PCIe scratch/control/interrupt/status/RX/bus/cfg/TX/LTR/DPA/PME/requester/error/link-speed fields, including F0/F1 DPA substate power allocation arrays.
- `aid_nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF MM and RSMU indirect index/data/high-index fields.
- `aid_nbio_nbif0_bif_bx_BIFDEC1`: BIF bus coherency and traffic-class fields, MM indirect access control, resets, interrupt control, CLKREQ/PERST/PX pad controls, feature controls, HDP atomic limits, doorbell and RAS interrupt controls, FB enable, master/slave pending bits, BACO control and exit timers, GFX address LUTs, HDP flush remap addresses, BIF ring-buffer controls, mailbox index, and MP1 BACO interrupt bit.
- `aid_nbio_nbif0_rcc_dev0_BIFDEC1`: RCC error interrupt enable, BACO request disable bits, reset enables, VDM support, lane margining parameter fields, GPUIOV and host-VM controls, console IOV offsets/stride, peer register ranges, bus control and payload sizing, config apertures, XDMA bounds, feature/chicken bits, bus/devfunc lists, peer FB offsets, link controls, requester-ID restore, LTR latency, and arbitration fields.
- `aid_nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: four GFX MSI-X vector table entries plus pending-bit-array fields.
- `aid_nbio_nbif0_rcc_strap_BIFDEC1`: BIF global straps, downstream port straps, EPF0/EPF1 straps, PCIe capability controls, link-generation enables/disables, ACS/AER/ARI/LTR/OBFF/atomic/DPA/PASID/resize-BAR/MSI/MSI-X capability straps, BAR aperture sizing, SR-IOV mapping, GPUIOV VSEC fields, and power-management straps.
- `aid_nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF BME and atomic error logs, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush request/done bitmaps for CP/SDMA/reserved engines, transaction-pending fields, mailbox transmit/receive buffers, mailbox control/interrupt bits, VM/HV mailbox fields, and compute/memory partition capabilities/status.
- `aid_nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 RCC error log, doorbell aperture enable, config memsize/reserved, and IOV function identifier fields.
- `aid_nbio_nbif0_gdc_GDCDEC`: beginning of GDC A2S control registers for client lanes and software paths, including static virtual-channel controls, response mapping, ordering, steering, and WRR weight fields.

## Control Flow

There is no runtime control flow in this chunk. It influences control flow indirectly through compile-time macro expansion in NBIO and RAS driver code.

The typical consuming flow is:

1. A C source includes `nbio_7_9_0_offset.h` and `nbio_7_9_0_sh_mask.h`.
2. SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET` use `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` from the offset header to address hardware registers.
3. Field helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` paste the register and field tokens into this header's `__SHIFT` and `_MASK` symbols.
4. The resulting value is read from, modified, or written to NBIO hardware.

Examples visible in consumers include `nbio_v7_9_get_rev_id()` extracting `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0__STRAP_ATI_REV_ID_DEV0_F0`, `nbio_v7_9_mc_access_enable()` writing `BIF_BX0_BIF_FB_EN__FB_READ_EN_MASK` and `BIF_BX0_BIF_FB_EN__FB_WRITE_EN_MASK`, and NBIO RAS code including this header while registering NBIF interrupt sources.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO 7.9.0 registers.
- State affected by consumers includes PCIe root/endpoint behavior, hidden config-space decode, AER/error reporting, FLR/LTR/PME/link-state behavior, scratch and mailbox exchange, MM/RSMU indirect access, BIF ring-buffer operation, HDP coherency flush requests and completion polling, doorbell aperture and interrupt behavior, BACO entry/exit timing, GPUIOV/SR-IOV apertures, host bus/devfunc capture, peer FB offsets, MSI-X vectors, strap-reported PCIe capabilities, and partition capability/status reporting.
- Some bitfields are status/clear pairs or request/done pairs. For example doorbell/RAS interrupt fields include status and clear bits, BIF ring-buffer write pointer has overflow and overflow-clear fields, atomic/BME logs have clear bits, and HDP flush request/done registers use matching engine bitmaps.
- Full-width scratch/mailbox/index fields carry opaque firmware/BIOS/driver values. The header does not define those payload protocols.

## Dependencies

- Direct consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk's field definitions are not useful for MMIO access without the corresponding `reg*` offsets and `*_BASE_IDX` values.
- Register access depends on SOC15 macros in `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- Field extraction and insertion depend on `REG_GET_FIELD` and `REG_SET_FIELD` in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`.
- Interrupt source IDs used beside these NBIO registers come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Several field groups are mirrored across neighboring generated NBIO headers such as `nbio_4_3_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`; the shared naming pattern supports common driver code, but this file remains the ASIC-specific contract for NBIO 7.9.0.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently modify the wrong hardware field.
- The token-pasting ABI is strict. Renaming `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0__STRAP_ATI_REV_ID_DEV0_F0_MASK`, for example, would break `REG_GET_FIELD(..., RCC_STRAP0_RCC_DEV0_EPF0_STRAP0, STRAP_ATI_REV_ID_DEV0_F0)` even if the numeric value stayed correct.
- Shift and mask pairs must remain consistent. For a field of width `n`, the mask must equal the unshifted width mask shifted by the `__SHIFT` value. This chunk ends before the `_MASK` lines for `GDC0_A2S_CNTL_SW2`, so chunk-local pair validation must allow that cross-chunk continuation.
- Some comment-only register names have no visible field macros in this chunk, such as `BIF_BX0_BIF_RLC_INTR_CNTL`, `BIF_BX0_BIF_VCE_INTR_CNTL`, `BIF_BX0_BIF_UVD_INTR_CNTL`, `BIF_BX0_CC_BIF_BX_PINSTRAP0`, and several EPF1 strap placeholders. A generator or checker must not assume every comment line is followed by defines.
- Several fields describe write-one-clear, status, lock, strap, or hardware-initialized controls. Generic read-modify-write use can be risky if consumers do not account for clear-on-write or lock semantics.
- Full-width `0xFFFFFFFFL` masks intentionally expose entire registers. Using them through field helpers is safe syntactically but gives no semantic validation of payload bits.
- This chunk opens the include guard but does not close it. The complete header continues far beyond line 2526, so this range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_9_0_sh_mask.h` after line 2526 contains the missing `GDC0_A2S_CNTL_SW2` mask definitions, additional GDC/NBIO register fields, and the final `#endif`.
- The matching `nbio_7_9_0_offset.h` is outside this chunk; absolute register offsets and base-index pairings cannot be verified here.
- Field default values are not present in this chunk. Any reset/default-state analysis requires the matching generated default headers or hardware documentation.
- Runtime semantics for BIOS/driver/FW scratch payloads, VM/HV mailbox messages, GPUIOV VSEC contents, partition modes, and strap-derived capabilities are defined by consumers or firmware outside this chunk.
- The actual interrupt enable/disable/programming paths for RAS, doorbells, HDP flush, and BIF ring handling are outside this header. This chunk only exposes the bit layout those paths may use.
