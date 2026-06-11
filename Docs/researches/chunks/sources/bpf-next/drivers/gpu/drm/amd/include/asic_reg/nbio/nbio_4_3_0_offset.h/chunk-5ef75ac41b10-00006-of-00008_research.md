## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

Partial generated-style register offset header for AMD NBIO 4.3.0. This chunk is entirely preprocessor constants: `reg...` offset macros plus matching `..._BASE_IDX` selectors. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- `regPCIEMSIX_VECT173_*` through `regPCIEMSIX_VECT255_*`: MSI-X table entries, each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, with contiguous offsets from roughly `0x1c2b4` through `0x1c3ff`; all use base index `5`.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`: MSI-X pending bit array registers at `0x1c400`-`0x1c407`, also base index `5`.
- Shadow/config access blocks: `regSHADOW_*`, `regSUC_INDEX`, `regSUC_DATA`, `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`.
- RCC strap registers: dense sets for device ports, BIF straps, and endpoint functions, including `regRCC_STRAP1_*`, `regRCC_DEV*_PORT_STRAP*`, and many `regRCC_DEV*_EPF*_STRAP*` names.
- BIF reset/control/status blocks: `regHARD_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_*_INTR_*`, FLR reset controls, D-state values, and D3HOT/D0 reset controls.
- BIF misc and error/credit/perf controls: `regBIFC_*`, `regNBIF_*`, `regSMN_MST_*`, PASID/error logging, power/clock controls, timeout detection, pool credit allocation, and high/low performance counter halves.
- RAS registers: `regBIFL_RAS_CENTRAL_*`, `regBIFL_RAS_LEAF*_CTRL/STATUS`, and IOHUB RAS signaling registers.
- PCIe/RCC/BIF decode blocks around base `0x10120000`: endpoint/downstream/device control registers, BIOS/driver/FW scratch registers, MMIO CAM remap registers, mailbox registers, GPU IOV controls, VF access enables/statuses, HDP flush/coherency controls, and doorbell aperture controls.
- GDC SION blocks use base index `3` instead of `5`, with offsets around `0x4f7400` and `0x4f7600`. These define DMA/HST client arbitration, burst target, timeslot, pool credit, SION control, and `S2A_DOORBELL_ENTRY_*_CTRL` registers.

Dependencies and integration role: this header is a low-level ABI/register map consumed by AMDGPU/NBIO code that needs symbolic register offsets. The paired `_BASE_IDX` macros are as important as the offsets because callers typically combine a register offset with a register-base table index when issuing MMIO/register access. The file’s comments identify hardware address blocks and base addresses, but the visible code itself only provides constants.

Risks and gotchas:

- The chunk starts and ends mid-file, so nearby guards, includes, earlier vector definitions, and later GDC definitions are unavailable.
- Many macros intentionally share the same offset, especially DPA/substate power allocation symbols such as several `regRCC_EP_DEV0_1_PCIE_F1_DPA_SUBSTATE_PWR_ALLOC_*` at `0x8d6a`/`0x8d6b` and several `regRCC_EP_DEV0_2_PCIE_F0_*` aliases around `0x8d70`-`0x8d72`. Treat duplicate offsets as hardware aliases unless confirmed otherwise.
- Numbering is sparse in strap blocks; missing strap numbers should not be filled in manually.
- Base index changes from `5` to `3` for GDC/SION registers, so copy-paste mistakes across address blocks would target the wrong register base.
- This appears generated or vendor-derived; manual edits risk desynchronizing register names, offsets, and base index metadata.

Study notes: read this file as a register namespace, not logic. The useful mental model is address block first, then register family, then per-function/per-vector repetition. For driver tracing, search for exact macro names such as `regBIF_BX_PF1_GPU_HDP_FLUSH_REQ`, `regBIF_BX1_BIF_DOORBELL_CNTL`, or `regPCIEMSIX_PBA_0` in consumer code to see how NBIO register accesses are formed.
