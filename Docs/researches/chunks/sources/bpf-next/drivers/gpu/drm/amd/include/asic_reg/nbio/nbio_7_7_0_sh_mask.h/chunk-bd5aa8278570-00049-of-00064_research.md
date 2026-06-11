## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly in the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No functions, types, or executable logic appear here; the file is consumed by driver code that reads, writes, or composes MMIO/SMN/PCIe register values.

Important visible areas:

- PCIe/NBIF error action controls for ports B-F and NBIF1 ports A-C:
  - Repeated fields include `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.
  - These define how SERR, fatal, non-fatal, correctable, external, and parity errors trigger APML reporting, interrupts, link disable, or sync-flood behavior.
- RAS/APML status and control:
  - `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, `INTERNAL_POISON_STATUS`, `EGRESS_POISON_STATUS_LO/HI`, poison masks/severity, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
  - These are relevant to error containment, poison propagation, NMI/sync-flood signaling, and platform management reporting.
- IOAPIC feature enable:
  - `FEATURES_ENABLE` exposes IOAPIC extension, secondary IOAPIC, processor mode, and INTx level-only mode bits.
- IOMMU L2A/L2 cache controls:
  - `L2_PERF_CNTL_*`, `L2_PERF_COUNT_*`, `L2_CONTROL_*`, DTC/ITC/PTC cache controls, way disables, hash masks, credit controls, update filtering, error rule controls, clock gating, page-size controls, memory power gating, and power-gate status/control.
  - These masks are ABI-relevant for programming IOMMU translation caches and performance counters.
- BIF/BX indirect access and scratch registers:
  - `BIF_BX_PF2_MM_INDEX/DATA/INDEX_HI`, `BIF_BX2_PCIE_INDEX/DATA`, `BIOS_SCRATCH_*`, `SBIOS_SCRATCH_*`.
  - These support indexed register access paths and firmware/BIOS scratch communication.
- PCIe strap/configuration registers:
  - `RCC_STRAP3_RCC_BIF_STRAP*`, `RCC_STRAP3_RCC_DEV0_PORT_STRAP*`, `RCC_STRAP3_RCC_DEV0_EPF0_STRAP*`, and `EPF1_STRAP*`.
  - Visible fields cover PCIe generation enable/disable through Gen5, ACS/AER/ATS/PASID/SR-IOV, BAR sizing, VGA disable, device/vendor/subsystem IDs, DPA, PME, FLR timing, link width/speed, lane equalization, power budget, and multifunction support.
- Endpoint/downstream PCIe control:
  - `RCC_EP_DEV0_3_EP_PCIE_*`, `RCC_DWN_DEV0_3_DN_PCIE_*`, `RCC_DWNP_DEV0_3_PCIE_*`.
  - Fields cover interrupt enables/status, error reporting, AER timeout logging, RX ignore controls, LTR, DPA substate power allocation, PME timers, requester ID, hidden config decoding, link speed straps, and link notification disable.
- RCC/GPU IOV and aperture configuration:
  - `RCC_DEV0_EPF0_1_RCC_*`, `RCC_DEV0_2_RCC_*`, `RCC_DEV0_3_RCC_*`.
  - Visible fields include SR-IOV invalid access status/interrupts, doorbell aperture enable/reset, config memory size, IOV function identifier, BACO request disables, VDM support, margining parameters, GPUIOV regions, host VM enable, console IOV VF offset/stride, peer register ranges, bus control, VGA/config apertures, and XDMA bounds.

Dependencies are implicit: this header depends only on the C preprocessor and fixed-width register semantics. It likely pairs with a companion address header defining register offsets; this chunk only provides bit positions and masks, not addresses or access helpers.

Integration role: driver code can use these constants with read-modify-write helpers to isolate fields, set feature straps, decode status registers, and program hardware control registers without hard-coded bit literals. Because these constants describe hardware ABI, correctness is tied directly to the ASIC register specification.

Risks and study notes:

- This is a partial chunk and begins mid-definition, so surrounding include guards, license, generation metadata, and earlier register blocks are not visible.
- Many names are highly repetitive across ports/functions; copy-paste or generator mistakes would be hard to spot manually.
- Multi-bit fields require shifting values before masking; masks alone are not enough for safe writes.
- Some masks cover full `0xFFFFFFFFL` registers, while others expose sparse fields; read-modify-write is important to avoid clobbering reserved bits.
- Strap fields affect PCIe capabilities and device identity, so misuse can change enumeration, SR-IOV behavior, link training, or error reporting.
