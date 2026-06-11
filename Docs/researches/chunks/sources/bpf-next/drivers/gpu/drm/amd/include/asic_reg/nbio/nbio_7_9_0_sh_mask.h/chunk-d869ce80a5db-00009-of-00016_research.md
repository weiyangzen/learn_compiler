## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, or test hardware MMIO register values. The view is partial: it begins mid-register near `BIF_BX1_NBIF_GFX_ADDR_LUT_14` and ends mid-definition in `NB_SPARE2`.

Important symbol groups visible:

- `BIF_BX1_*`: VF enable/status controls for register writes, doorbells, and frame-buffer access across `VF0` through `VF30`; HDP flush remap controls; BIF ring-buffer control/base/read/write pointer fields; mailbox index and MP1 interrupt control; pad controls; VCN GPUIOV config sizing.
- `BIF_BX_PF1_*`: PF1 BIF status/error logging, doorbell GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP/SDMA/reserved engines, transaction pending, GFX address LUT bypass, PF mailbox message buffers/control/interrupts, VMHV mailbox, and partition compute/memory capability/status fields.
- `RCC_STRAP2_RCC_*`: strap-derived PCIe/BIF capability and configuration fields, including Gen3/Gen4/Gen5 disable/kill flags, link reset behavior, SWUS, ECRC, DLF, PHY speed enablement, power break/deglitch, endpoint/root-port PCIe capability straps, AER/ACS/ARI/ATS/PASID/SRIOV/MSI/MSI-X/FLR/PME settings, IDs, BAR aperture sizing, class code, and reset timing.
- `S2A_DOORBELL_ENTRY_0_CTRL` through `_15_CTRL`: repeated doorbell port controls with enable, AWID, fence, range offset/size, 64-bit support disable, range-offset deduction, and high address nibble fields. `S2A_DOORBELL_COMMON_CTRL_REG` adds a common fence-once trigger disable bit.
- `GDC1_*`: GDC A2S/S2A transaction mapping, static VC routing, tag allocation, response reorder controls, WRR weights, SHUB register protection, NBIF doorbell status, clock/power gating, early wakeup, and PG master/slave controls.
- `XCC_DOORBELL_FENCE`: per-XCC doorbell fence bits plus CP/remote-client sent and clear-pending status/control fields.
- `SHUB_*`: PF FLR reset, link reset, hard/soft reset enables, and SDP-port reset bits.
- `HST_CLK*`, `DMA_CLK*`, `NIC400_*`: syshub/direct clock reset behavior, QoS override, WRR weights, NIC400 outstanding transaction, rate/flow-control, latency, and QoS range fields.
- `NB_*`: visible northbridge scratch/control/spare register masks.

Dependencies are purely preprocessor-level: this header exports numeric constants and does not include code, types, functions, or local includes in the visible chunk. It depends on consumers using the AMDGPU register-access conventions consistently, typically pairing `__SHIFT` and `_MASK` symbols with register definitions from companion offset headers.

Integration role: this file is hardware ABI-adjacent. The masks encode exact bit layouts for NBIO/GDC/RCC strap/SR-IOV/doorbell/reset/QoS registers, so higher-level AMDGPU code can avoid hard-coded magic numbers when programming PCIe, virtualization, mailbox, reset, and coherency-flush behavior.

Risks:

- Many fields are security- and isolation-relevant, especially VF register-write, doorbell, frame-buffer, SR-IOV, ATS/PASID, ACS, BAR sizing, and VF protection bits. Incorrect masks could expose host or PF resources to VFs.
- Reset and FLR-related masks affect device recovery and virtualization reset semantics; wrong bit use can hang hardware or leave stale state.
- Repeated generated patterns are easy to misuse by copy/paste, especially PF vs VF, port number, EPF function, and `_REQ` vs `_DONE` register pairs.
- Some visible names appear typo-prone or vendor-generated as-is, such as `CHANGE_STATUE`, `RMOTE_CP_SENT`, and `CHICKEN`; consumers must use the exact macro names.
- The chunk is partial and ends mid-`NB_SPARE2`; do not assume completeness for this header from this view alone.

Study notes: treat the file as a register-field map, not business logic. Read symbols by prefix hierarchy: block/register/field, then pair `__SHIFT` with `_MASK`. For multi-bit fields, mask width gives the valid encoded range; for one-bit flags, shift and mask are equivalent forms for setting/testing. Repeated families such as `VF0..VF30`, `S2A_DOORBELL_ENTRY_N`, and `NIC400_2_ASIB_N` suggest table-driven use in nearby driver code, but that usage is not visible in this chunk.
