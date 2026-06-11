## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register-default header. It contains only preprocessor constants mapping NBIO/BIF/RCC/PCIe configuration register names to reset/default values. The visible region covers SR-IOV virtual-function blocks, PCIe switch/upstream configuration, PF config access windows, and endpoint function PCI config defaults.

Important symbol patterns:

- `mmBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT` and `mmRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: memory-mapped defaults for virtual functions, visible here for VF23 through VF30, continuing from a truncated prior VF23 line.
- `cfgBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT` and `cfgRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: config-space equivalents for VF0 through VF30.
- Per-VF register groups repeat the same blocks:
  - `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`
  - `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_IOV_FUNC_IDENTIFIER`
  - `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`
  - `DOORBELL_SELFRING_GPA_APER_*`, with `*_CNTL_DEFAULT` consistently `0x00000100`
  - HDP coherency flush controls and GPU flush request/done flags
  - mailbox transmit/receive DWORDs and control/interrupt fields
  - MSI-X vector address/data/control defaults, with vector control defaults consistently `0x00000001`
- `cfgPSWUSCFG0_1_*_DEFAULT`: PCIe upstream/switch config defaults, including standard PCI config fields, PCIe capability lists, MSI, VC, AER, ACS, LTR, ARI, L1 PM, DLF, 16GT PHY, lane equalization, margining, and CCIX/ESM-related defaults.
- `cfgBIF_CFG_DEV0_SWDS1_*_DEFAULT`: PCI bridge/switch downstream config defaults. Notable visible values include AMD vendor ID `0x00001002`, base class `0x06`, subclass `0x04`, PCIe cap `0x62`, MSI control `0x80`, and many PCIe extended capability defaults.
- `cfgBIF_CFG_DEV0_EPF0_1_*_DEFAULT`: endpoint function 0 config defaults. Notable visible values include vendor ID `0x1002`, device ID `0x7310`, adapter ID `0x73101002`, header `0x80`, cap pointer `0x48`, interrupt pin `0x01`, MSI control `0x84`, SR-IOV/PASID/ATS/Page Request capability defaults, and GPUIOV vendor-specific shadow/mailbox/framebuffer scheduling defaults.
- `cfgBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: endpoint function 1 config defaults begin near the end. Visible values include vendor ID `0x1002`, device ID `0xab38`, adapter ID `0xab381002`, interrupt pin `0x02`, and similar PCIe capability layout to EPF0.

Dependencies are implicit: this header depends on C preprocessing only and is meant to be included by AMDGPU/NBIO register programming code alongside companion address, mask, and shift headers. No functions, structs, includes, or runtime logic are visible in this chunk.

Integration role: these constants provide canonical reset/default values for ASIC register definitions. Driver code or register-dump tooling can use them to initialize, compare, restore, or document NBIO/PCIe config state for AMD GPU hardware, especially SR-IOV VF/PF and PCIe capability behavior.

Risks:

- The file is highly repetitive and likely generated; manual edits risk silent register mismatches across VF instances.
- Many defaults are `0x00000000`, so the nonzero values are semantically important and easy to miss: MSI-X vector control `0x1`, doorbell aperture control `0x100`, PCIe capability/list values, device IDs, adapter IDs, link capability/status defaults, SR-IOV page size defaults, and GPUIOV offsets.
- The chunk starts and ends mid-file, so header guards, includes, earlier PF/VF definitions, and the remainder of EPF1 are not visible.
- Register names encode addressing hierarchy; renaming or de-duplicating mechanically could break consumers expecting exact generated macro names.

Study notes: treat this as hardware ABI data rather than ordinary source logic. The useful reading strategy is to compare repeating VF blocks for anomalies, then isolate nonzero defaults in PCIe capability regions. The `mm*` versus `cfg*` prefix split appears important: visible `mm*` entries are MMIO-style defaults, while `cfg*` entries describe PCI/config-space defaults.
