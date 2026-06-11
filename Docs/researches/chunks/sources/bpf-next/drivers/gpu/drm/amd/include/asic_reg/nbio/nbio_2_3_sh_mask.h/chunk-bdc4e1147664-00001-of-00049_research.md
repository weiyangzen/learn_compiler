## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Partial generated-style AMDGPU register field header for NBIO 2.3. It defines C preprocessor constants for bit shifts and masks of NBIO/BIF/RCC/GDC/PCIe-related hardware registers. There are no functions, structs, includes, or executable logic in the visible chunk; integration is through other driver code including this header and using `*_SHIFT` / `*_MASK` macros to encode or decode MMIO/register fields.

Important symbol patterns:
- `REGISTER__FIELD__SHIFT` gives the bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned bitmask.
- Address block comments group registers by hardware decode block, e.g. `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_rcc_strap_BIFDEC1`, `nbio_nbif0_rcc_dev0_BIFDEC1`, `nbio_nbif0_gdc_GDCDEC`, and `nbio_pcie0_pswuscfg0_cfgdecp`.
- Header guard is `_nbio_2_3_SH_MASK_HEADER`.

Major visible register areas:
- Indirect MMIO/SYSHUB/PCIe access: `BIF_BX_PF_MM_INDEX`, `BIF_BX_PF_MM_DATA`, `SYSHUB_INDEX(_OVLP)`, `PCIE_INDEX`, `PCIE_DATA`.
- BIOS/SBIOS scratch registers: `SBIOS_SCRATCH_*`, `BIOS_SCRATCH_*`.
- Interrupt controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`, `EP_PCIE_INT_CNTL`, `EP_PCIE_INT_STATUS`, `BIF_DOORBELL_INT_CNTL`.
- PCIe straps/config: many `RCC_BIF_STRAP*`, `RCC_DEV0_PORT_STRAP*`, `RCC_DEV0_EPF0_STRAP*`, `RCC_DEV0_EPF1_STRAP*`, and `PSWUSCFG0_0_*` PCI config-space fields.
- SR-IOV / virtualization: `STRAP_SRIOV_*`, `RCC_DEV0_EPF0_RCC_IOV_FUNC_IDENTIFIER`, `BIF_BX_PF_*`, VF/PF doorbell and mailbox fields.
- Doorbell and ring buffer plumbing: `BIF_DOORBELL_CNTL`, per-engine doorbell ranges, `BIF_RB_CNTL`, `BIF_RB_BASE`, `BIF_RB_RPTR`, `BIF_RB_WPTR`.
- Power management and BACO: `BACO_CNTL`, `BIF_BACO_EXIT_TIMER*`, `NGDC_PG*`, `NGDC_MGCG_CTRL`.
- PCIe error handling/AER: `EP_PCIE_ERR_CNTL`, `PCIE_ERR_CNTL`, `RCC_ERR_INT_CNTL`, `RCC_FEATURES_CONTROL_MISC`.
- HDP flush/coherency: `BIF_BX_PF_GPU_HDP_FLUSH_REQ`, `BIF_BX_PF_GPU_HDP_FLUSH_DONE`, `*_HDP_*_FLUSH_CNTL`.

Dependencies are implicit: consumers need compatible AMDGPU register access helpers and matching register address definitions from neighboring ASIC register headers. This file only supplies field layout constants, so it depends on callers using the correct register address source and correct ASIC generation.

Integration role is ABI/hardware-interface critical. These constants encode the hardware contract between the Linux AMDGPU driver and NBIO 2.3 silicon. Incorrect masks or shifts would cause bad MMIO writes, broken PCIe configuration, lost interrupts, faulty SR-IOV behavior, or power-management failures.

Risks:
- The chunk is partial and ends mid-definition at `PSWUSCFG0_0_IRQ_BRIDGE_CNTL__VGA_DEC_MASK`, so completeness cannot be verified from this prompt.
- Masks use `L`-suffixed integer literals; consumers should avoid signed-width surprises and normally operate on 32-bit register values.
- Many fields are control bits for reset, FLR, AER, PCIe link speed, doorbells, and BACO; accidental writes can affect device availability or isolation.
- Repeated register families differ subtly between endpoint/downstream/function variants, so copy-paste use across `EP`, `DN`, `PF`, `VF`, `F0`, and `F1` names is error-prone.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Read alongside the matching address header for `nbio_2_3` to pair masks with register offsets.
- For field extraction, use `(value & MASK) >> SHIFT`; for writes, shift first and mask before OR-ing.
- Pay special attention to fields with clear/status pairing, such as interrupt clear bits and error-log clear bits, because status and write-to-clear semantics are usually register-specific and not described here.
