## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.2.0 PCIe configuration/register blocks. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` definitions used to extract or compose fields in hardware registers. There are no functions, structs, includes, or runtime logic visible here.

Important symbol groups:

- `BIFPLR4_*`: finishes PCIe port/root-complex style definitions for lane equalization, margining, CCIX/ESM, and transition control.
- `BIFPLR4_LANE_[0-15]_MARGINING_LANE_{CNTL,STATUS}`: repeated per-lane receiver, margin type, usage model, and payload fields.
- `BIFPLR4_PCIE_CCIX_*`: CCIX capability headers, ESM capability/status/control, supported data rates, calibration, retimer, and optimized TLP format controls.
- `BIFPLR4_ESM_LANE_[0-15]_EQUALIZATION_CNTL_{20GT,25GT}`: per-lane 20GT/25GT downstream/upstream TX preset masks.
- `BIFPLR5_*`: begins a new address block, `nbio_pcie0_bifplr5_cfgdecp`, defining PCI/PCIe config-space fields for another logical/root port.
- `BIFPLR5_COMMAND`, `STATUS`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_*`, `ROOT_*`: standard PCI/PCIe capability bitfields.
- `BIFPLR5_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ROOT_ERR_*`: Advanced Error Reporting status, masks, severities, header logs, and source IDs.
- `BIFPLR5_PCIE_ACS_*`, `MC_*`, `L1_PM_SUB_*`, `DPC_*`, `RP_PIO_*`: ACS, multicast, L1 PM substates, Downstream Port Containment, and Root Port PIO error reporting fields.
- `BIFPLR5_PCIE_ESM_*`: ESM capability/control fields and dense per-rate capability bits from `8P0G` upward; the chunk ends mid-definition at `BIFPLR5_PCIE_ESM_CAP_7__ESM_26P1G__SHIFT`.

Dependencies are implicit: consumers must pair these mask/shift macros with register address definitions from nearby ASIC register headers. The suffix convention matters: `__SHIFT` gives bit offset, while `_MASK` gives the already-positioned mask. Most constants use `L` suffix, so callers should avoid narrowing when combining with wider register values.

Integration role: this file is hardware ABI glue between AMDGPU driver code and NBIO PCIe/CCIX/ESM register layouts. It lets driver code read, modify, and test individual config-space fields without hard-coding bit positions. Because this is a register contract, correctness depends on exact numeric values and naming consistency with generated address headers and firmware/hardware documentation.

Risks and gotchas:

- The chunk starts and ends mid-file, so surrounding include guards, generated metadata, register address macros, and remaining `BIFPLR5_PCIE_ESM_CAP_7` definitions are not visible.
- Repeated per-lane macro blocks are highly regular; copy-generation errors would be easy to miss and could affect only one lane.
- Many fields are write-sensitive hardware controls, especially error masks, DPC trigger controls, link retraining/equalization, power management, and ESM enable/calibration bits.
- Some names include duplicated suffixes such as `BIFPLR5_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; this appears to follow the generator’s register-field naming convention, not necessarily a typo.
- Mask widths vary between 8, 16, and 32-bit registers; callers must use the correct register access width and not assume all masks are full 32-bit fields.

Study notes: treat this as data, not logic. The best way to read it is by register family: PCI config basics, PCIe capability, advanced capabilities, error handling, lane equalization, margining, and ESM/CCIX extensions. For any driver behavior question, search for the exact macro prefix, then verify whether code uses `mask`, `shift`, or helper macros to construct register values.
