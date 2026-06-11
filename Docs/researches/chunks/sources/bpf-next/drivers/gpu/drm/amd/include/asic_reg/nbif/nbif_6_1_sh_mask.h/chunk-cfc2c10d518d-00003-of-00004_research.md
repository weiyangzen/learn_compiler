## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIF 6.1 register bit-mask header. It defines `#define` constants for extracting or setting fields in PCIe/NBIF-related MMIO/config registers. The file contains no functions, types, includes, or executable logic in this view; its role is ABI/hardware-interface description for driver code that reads/writes registers elsewhere.

Important symbol groups visible here:

- PCIe capability/config masks: BAR capability/control, power budget, DPA, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, MSI-X, slot control/status, bridge bus/memory windows.
- GPU virtualization / SR-IOV: `PCIE_SRIOV_*`, `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, VF frame-buffer allocation masks, VM/HV mailbox masks, `BIF_GPUIOV_RESET_NOTIFICATION`, mailbox transmit/receive buffers and interrupt bits.
- Doorbell and interrupt routing: `BIF_*_DOORBELL_RANGE`, `BIF_DOORBELL_CNTL`, `BIF_DOORBELL_INT_CNTL`, global doorbell aperture masks, self-ring GPA aperture masks.
- Reset and FLR control: `SHUB_PF_FLR_RST`, `SHUB_PF0_VF_FLR_RST`, `SHUB_HARD_RST_CTRL`, `SHUB_SOFT_RST_CTRL`, `BX_RESET_EN`, `BX_RESET_CNTL`, RCC reset masks.
- Power/clock management: `BACO_CNTL`, BACO exit timers, `SYSHUB_DS_CTRL_*`, `SYSHUB_CG_CNTL`, `NGDC_MGCG_CTRL`, clock/deepsleep/bypass/immediate-enable masks.
- QoS/arbitration/performance: `A2S_CNTL_*`, `DMA_CLK*_SW*_CL*_CNTL`, `BIF_GMI_WRR_WEIGHT`, `BIF_PERFMON_CNTL`, perf counter result masks.
- RAS/error handling: `GDC_RAS_LEAF*_CTRL`, `PCIE_ERR_CNTL`, `EP_PCIE_ERR_CNTL`, RX ignore/error masks, atomic error log masks.
- Strap/configuration fields: `RCC_DEV*_PORT_STRAP*`, `RCC_DEV0_EPF*_STRAP*`, duplicated internal strap names prefixed with `RCCSTRAPRCCSTRAP_`.

Dependencies are implicit: consumers need matching register address definitions, likely from the companion NBIF 6.1 offset/header files. These masks are meaningful only with the correct register address and field shift definitions; this chunk exposes masks but not shifts.

Integration role: this header lets AMDGPU low-level code avoid hard-coded bit constants when programming PCIe capabilities, NBIF routing, GPU virtualization, reset, power, doorbell, mailbox, and system hub behavior. It is hardware-contract source, not policy code.

Risks:

- The chunk begins mid-token (`_CNTL__BAR_SIZE__MASK`) and ends truncated (`RCCSTRAPRCCSTRAP_R`), so this is not a complete file view.
- Many fields are repeated families with identical masks across lanes, VFs, clients, and clocks; copy/paste or generator errors would be hard to spot manually.
- Several masks represent enable/clear/status bits in the same register families. Incorrect read-modify-write handling in consumers could clear status or trigger reset/FLR unintentionally.
- Full-width `0xFFFFFFFFL` masks indicate opaque 32-bit payload registers; callers must know semantics from other sources.
- The `L` suffix and 32-bit masks assume C integer handling compatible with kernel register helpers; signedness mistakes in consumers could matter for high-bit masks such as `0x80000000L`.

Study notes: read this together with the corresponding register offset header and any `__SHIFT` definitions. Focus on families: PCIe standard capabilities, GPUIOV/SR-IOV, doorbells/mailboxes, BACO/power, SYSHUB QoS, reset/FLR, and RCC strap programming. Treat names as the primary documentation of bit meaning; this header itself provides no comments beyond address-block/register labels.
