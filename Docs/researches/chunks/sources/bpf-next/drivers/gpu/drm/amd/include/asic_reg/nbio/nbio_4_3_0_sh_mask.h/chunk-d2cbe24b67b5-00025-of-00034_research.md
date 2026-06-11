## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a register-field mask header for AMD NBIO 4.3.0. It contains no executable logic, only `#define` constants for bit shifts and masks used to pack/unpack MMIO and config-space register fields. The visible slice covers several hardware blocks: PF1 BIF status/mailbox registers, `RCC_STRAP2_*` strap/config registers, GDC DMA/HST SION scheduling registers, S2A doorbell routing controls, GDC misc/RAS/reset controls, SHUB reset controls, and a large PCI/PCIe upstream-switch config-space block `PSWUSCFG0_1_*`.

Important symbols/configuration:
- `BIF_BX_PF1_*` exposes per-engine HDP flush completion bits, transaction-pending flags, mailbox TX/RX payload words, mailbox valid/ack interrupts, and VMHV mailbox fields.
- `RCC_STRAP2_RCC_BIF_STRAP*`, `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`, `RCC_STRAP2_RCC_DEV0_EPF*_*` encode static platform/device capabilities and policy: Gen3/4/5 disable/kill flags, PCIe equalization presets, reset timings, AER/ACS/ATS/PASID/SR-IOV/atomic support, BAR sizing, vendor/device/subsystem IDs, power budgeting, and link/PM behavior.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*` provide repeated CL0..CL3 scheduling knobs for burst targets, timeslots, and pool-credit allocation, plus `*_CNTL_REG0/1` for clock-gating overrides and livelock hysteresis.
- `S2A_DOORBELL_ENTRY_0..15_CTRL` defines per-port enable, AWID, fence, address-range offset/size, 64-bit support disable, and high address nibble; `S2A_DOORBELL_COMMON_CTRL_REG` adds a global fence trigger control.
- `GDC1_*` fields expose arbitration and power-gating knobs for NGDC/ATDMA/S2A, while `GDCSOC_RAS_*` and `SHUB_*RST*` define RAS error handling, propagation, status, and reset routing.
- `PSWUSCFG0_1_*` mirrors PCI/PCIe config header and capability layout: command/status, BARs, bus numbering, ROM BAR, PM capability, PCIe capability, device/link caps and controls.

Dependencies and integration role:
- This header is data-only; drivers consume it alongside register address definitions and MMIO helpers to read/modify/write hardware registers safely.
- The repeated `__SHIFT`/`__MASK` convention implies callers compose values with shifts and masks rather than hardcoding bit positions.
- PCIe-facing definitions here are integration-critical because they bridge low-level register programming with standards-visible capabilities such as AER, ACS, LTR, ATS, PASID, SR-IOV, link speed/width, and power management.

Risks:
- Misusing these macros can silently corrupt unrelated fields; many registers pack multiple unrelated policies into one 32-bit word.
- Strap and capability fields look hardware/firmware-contract sensitive: writing wrong values could misadvertise PCIe capabilities, break reset/link training, or misconfigure SR-IOV/BAR layout.
- Repetitive blocks (`CL0..CL3`, `PORT0..15`, `EPF0/EPF1`) are easy copy/paste hazards for driver code.
- Reserved bits/fields are present; callers must avoid writing arbitrary full-register constants.

Study notes:
- Treat this as the bitfield dictionary for NBIO/GDC/PCIe programming, not as behavior documentation.
- The highest-value clusters in this chunk are the strap registers, doorbell routing controls, GDC SION credit/timeslot registers, and PCIe config-space masks.
- When tracing runtime behavior, look for call sites that combine `*_SHIFT` and `*_MASK` from the same register family; those sites will reveal actual policy decisions and reset/link sequencing.
