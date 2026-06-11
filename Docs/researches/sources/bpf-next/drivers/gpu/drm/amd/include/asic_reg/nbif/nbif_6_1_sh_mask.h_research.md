# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h/chunk-cfc2c10d518d-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h/chunk-cfc2c10d518d-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h/chunk-cfc2c10d518d-00003-of-00004_research.md` |
| 4 | 786432-985043 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h/chunk-cfc2c10d518d-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cfc2c10d518d-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

This is an AMD GPU NBIF 6.1 register bit-position header. The visible chunk contains only preprocessor constants of the form `REGISTER__FIELD__SHIFT`, grouped by `// addressBlock:` comments. It has an include guard `_nbif_6_1_SH_MASK_HEADER` and no visible includes or executable code.

Important symbol groups include PCI config-space fields (`VENDOR_ID`, `COMMAND`, `STATUS`, BARs), PCIe capabilities (`PCIE_CAP`, `DEVICE_CAP`, `LINK_CAP`, `DEVICE_CNTL*`, `LINK_CNTL*`), interrupt capabilities (`MSI_*`, `MSIX_*`), AER/error-reporting fields (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`), virtualization/IOMMU-related capabilities (`ACS`, `ATS`, `PRI`, `PASID`, `SRIOV`, GPUIOV VSEC), doorbell registers, reset controls, SYSHUB/GDC/SION QoS and clock/power controls, BACO power-state controls, MMIO indirection registers, RCC/root-complex controls, and extensive strap fields for endpoint/root-port capability synthesis.

Dependencies are minimal at the source level: this header depends only on the C preprocessor. Its practical dependency is on matching register offset/mask definitions and driver code that uses these shift values to pack/unpack MMIO or PCI config register fields. The file is ABI/binary-tooling relevant because these constants encode hardware-visible bit layouts; changing a shift changes the generated register value written to the GPU.

Integration role: this is low-level hardware-description data for the AMD DRM driver. Driver code can use these macros with masks to configure PCIe link behavior, BAR sizing, MSI/MSI-X, SR-IOV/GPUIOV, doorbell apertures, reset flows, error reporting, clock gating, power management, and fabric/QoS behavior for NBIF 6.1 ASICs.

Risks: the macros are global and untyped, so misuse is easy and compile-time validation is limited. Many fields reach high bits such as `0x1f`; callers must use unsigned 32-bit operations when constructing masks or shifted values. The repeated lane, VF, CL, and strap patterns are susceptible to copy/paste or off-by-one mistakes. Several controls are operationally sensitive, including FLR/reset, BACO power-off, doorbell aperture, AER masking, SR-IOV enablement, and PCIe link controls. The chunk ends mid-definition at `BIF_ATOMIC_ERR`, so this is an incomplete view of the file.

Study notes: treat this header as generated register metadata, not algorithmic logic. Read it alongside the corresponding offset/mask header and the call sites that write these registers. Pay special attention to fields ending in `_EN`, `_DIS`, `_RESET`, `_MASK`, `_STATUS`, and `_CLEAR`, since their write semantics may differ even when represented here only as bit shifts.

### Chunk 2: `chunk-cfc2c10d518d-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

Partial chunk of an AMDGPU NBIF 6.1 ASIC register bitfield header. The visible code is entirely C preprocessor definitions for hardware register field shifts and masks, grouped by generated `addressBlock` comments. It has no functions, types, includes, or executable logic in this chunk.

Purpose: provide symbolic bit positions and masks for NBIF/PCIe-related MMIO register fields so driver code can compose, extract, and update hardware register values without hard-coded bit numbers.

Important symbols/configuration:
- `*_SHIFT` macros dominate the first part, using the convention `REGISTER__FIELD__SHIFT`.
- Later `*_MASK` macros start at `//MASK`, using `REGISTER__FIELD__MASK`.
- Visible functional areas include:
  - Doorbell and HDP flush registers: `DOORBELL_SELFRING_*`, `GPU_HDP_FLUSH_REQ`, `GPU_HDP_FLUSH_DONE`.
  - Mailbox registers: `MAILBOX_*`, `BIF_VMHV_MAILBOX`.
  - RCC/PCIe strap fields for devices/functions: many `RCC*_PORT_STRAP*`, `RCC_DEV*_EPF*_STRAP*` definitions.
  - Reset and FLR control/status/mask fields: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `DEV0_PF*_FLR_RST_CTRL`, `BIF_*_INTR_*`, `BIF_PF0_VF_FLR_*`.
  - Misc NBIF controls: BME error logs, DMA attribute override, virtual wire controls, clock/deep-sleep controls, SMN controls, performance counters.
  - RAS controls: `BIF_RAS_LEAF*_CTRL`, `BIF_IOHUB_RAS_IH_CNTL`.
  - PCIe power/LTR/sticky restore fields: `RCC_PFC_*` and `RCCPFCAMDGFXAZ_*`.
  - MSI-X table/PBA definitions for vectors `0..31`: `PCIEMSIX_VECT*_ADDR_*`, `*_MSG_DATA`, `*_CONTROL`, `PCIEMSIX_PBA`.
  - PCI config-space masks: `VENDOR_ID`, `COMMAND`, `STATUS`, PCIe capability, MSI/MSI-X, AER, VC, serial number, BAR resize-related fields.
- The chunk begins mid-definition, so the first visible `_LOG__CLEAR_UR_ATOMIC_OPCODE__SHIFT` line is incomplete context.

Dependencies and integration role:
- Depends only on the C preprocessor. Consumers likely combine these with register address definitions and helper macros elsewhere in the AMDGPU driver.
- This file is ABI/hardware-interface relevant: values encode the NBIF 6.1 register layout and must match silicon documentation.
- Register-access code will use these constants for bit masking/shifting during PCIe setup, SR-IOV, FLR/reset handling, RAS/error reporting, MSI/MSI-X setup, doorbell aperture setup, and power-management transitions.

Risks:
- All macros are global; generic names like `COMMAND__BUS_MASTER_EN__MASK` or `STATUS__...` can collide if included too broadly.
- Generated register headers are brittle: a single wrong shift/mask silently corrupts hardware programming.
- Many repeated per-PF/per-VF definitions invite copy/paste or generation errors; review should compare against the authoritative register database, not nearby patterns alone.
- `L`-suffixed masks such as `0xFFFFFFFFL` rely on C integer sizing/sign behavior; consumers should use appropriate unsigned register types.
- Partial chunk visibility means include guards, generation metadata, and earlier/later paired definitions are not visible here.

Study notes:
- Treat this as data, not logic. The key is understanding naming: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD__MASK` gives the field mask.
- The file maps several NBIF subdomains: RCC straps, reset/FLR, BIF misc, RAS, PCIe config space, MSI-X, and SYSHUB indirect registers.
- For driver changes, search for the exact macro name in consumers before editing; edits affect low-level hardware programming paths.

### Chunk 3: `chunk-cfc2c10d518d-00003-of-00004`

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

### Chunk 4: `chunk-cfc2c10d518d-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

Partial view of an AMDGPU NBIF 6.1 register bit-mask header. This chunk contains only preprocessor `#define` constants for register field masks, grouped by commented hardware address blocks. It has no functions, types, includes, or executable logic in the visible range.

Purpose: provide C macros naming bit masks for AMD NBIF/BIF hardware registers so driver code can isolate, set, clear, or test fields in 32-bit register values.

Important visible groups:

- `RCC*_STRAP*` masks: PCIe endpoint strap configuration for `DEV0` functions `F0` through `F7` and `DEV1` functions `F0` through `F2`. Fields cover device/revision IDs, function enable, D-state support, MSI/MSI-X, AER/ACS/ATS-like capabilities where present, BAR/aperture sizing, resize BAR, class codes, SR-IOV/VF mapping, doorbell apertures, USB/SATA-specific strap bits, and subsystem/vendor IDs.
- `bif_rst_bif_rst_regblk`: hard/soft/self reset controls, FLR reset controls, D3hot-to-D0 reset handling, reset interrupt status/masks, PF/VF FLR status/masks, D-state target/ack fields, and transaction-idle indicators.
- `bif_misc_bif_misc_regblk`: miscellaneous scratch, interrupt line polarity/enable, outstanding VC allocation, BIFC behavior controls, BME error logs and clear bits, DMA attribute override registers, virtual-wire controls, clock/deep-sleep controls, SMN master controls, performance counters, and selected interrupt vector controls.
- `bif_ras_bif_ras_regblk`: RAS poison/parity detection, error-event/stall controls, RAS interrupt enable, and IOHUB virtual-wire trigger masks.
- `rcc_pfc_*`: PCIe function control masks for LTR latency fields, PME restore state, sticky AER/TLP restore registers, and auxiliary power overrides. Both `amdgfx` and `amdgfxaz` prefixed variants are visible.
- `pciemsix_amdgfx_MSIXTDEC`: MSI-X table vector masks for vectors `0` through `31`, each with low/high message address, message data, and control mask bit.
- `pciemsix_amdgfx_MSIXPDEC`: MSI-X pending bit array mask.
- `syshub_mmreg_ind_syshubind`: Syshub deep-sleep, QoS, WRR weight, clock-gating, transaction-idle, scratch, and high-precision timer masks for SOCCLK/SHUBCLK and DMA clock domains.

Dependencies and integration role: consumers are expected to combine these masks with register addresses and shift definitions from companion generated headers or local register access helpers. The visible macros only encode masks, not shifts or register offsets. Integration is ABI/hardware-contract sensitive: macro names map directly to hardware register fields and should remain stable for driver code that manipulates NBIF PCIe, reset, interrupt, RAS, MSI-X, and syshub behavior.

Risks:

- Values are raw hardware constants; an incorrect mask can silently corrupt adjacent fields.
- Many repeated PF/VF patterns make copy/paste errors hard to spot.
- Some names use unusual prefixes such as `RCCSTRAPRCCSTRAP_` and spelling like `OVERIDE`; these may be generated and should not be “cleaned up” casually because downstream code may depend on exact macro names.
- The chunk starts mid-file, so earlier include guards, shift macros, register offsets, and related definitions are not visible.
- The header ends with `#endif`, implying this is the final file segment.

Study notes: treat this as generated ASIC register metadata. Read it by address block first, then by repeated device/function families. For actual bitfield use, pair each `__MASK` macro with the matching shift macro or helper from the surrounding register header set before writing driver code.
