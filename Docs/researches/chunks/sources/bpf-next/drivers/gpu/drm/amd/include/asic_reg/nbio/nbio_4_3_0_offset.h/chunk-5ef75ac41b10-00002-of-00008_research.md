## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style register offset header for AMD NBIO 4.3.0. It contains only `#define` constants mapping symbolic register names to absolute configuration/MMIO addresses. There are no functions, structs, includes, or guards visible in this partial view.

Important symbol groups visible here:

- `cfgPSWUSCFG0_0_*`: tail of a PCIe capability/config block, including multicast, LTR, ARI, data link feature, 16GT/32GT link, lane equalization, and margining registers.
- `cfgBIF_CFG_DEV0_RC0_*`: root-complex-like PCI config space at base `0xfffe10100000`, including standard PCI header fields, PM capability, PCIe capability, MSI, SSID, VC, device serial number, AER, ACS, data-link feature, 16GT/32GT, equalization, and margining registers.
- `cfgBIF_CFG_DEV0_EPF{0..3}_0_*`: endpoint function config spaces starting at `0xfffe10200000`, `0xfffe10201000`, `0xfffe10202000`, and `0xfffe10203000`. EPF0/EPF1 include broader capability coverage such as BAR enhanced capability, power budget, DPA, ACS, PASID, multicast, LTR, ARI, SR-IOV, VF resize BAR, and high-speed link/margining controls. EPF2/EPF3 show a smaller visible set ending around ARI-related registers in this chunk.
- `cfgBIF_CFG_DEV0_EPF0_VF{0..11}_0_*`: virtual-function PCI config-space aliases beginning at `0xfffe10300000` with `0x1000` spacing per VF. VF blocks repeat standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP prefix logs, and ARI registers. The chunk ends mid-definition in VF11.
- `cfgPCIE_INDEX`, `cfgPCIE_DATA`, `cfgSUM_INDEX`, `cfgSUM_DATA`, `cfgSUC_INDEX`, `cfgSUC_DATA`: indexed register access windows.
- `cfgBIOS_SCRATCH_*`, `cfgSBIOS_SCRATCH_*`, `cfgDRIVER_SCRATCH_*`, `cfgFW_SCRATCH_*`: scratch registers for firmware/BIOS/driver communication.
- `cfgBIF_*`, `cfgRCC_*`, `cfgEP_PCIE_*`, `cfgDN_PCIE_*`: NBIF/BIF/RCC/endpoint/downstream control, strap, reset, interrupt, BACO, doorbell, mailbox, HDP flush/coherency, GPUIOV, peer, bus-number, and link-control registers.
- `cfgRCC_DEV0_EPF0_GFXMSIX_*`: MSI-X vector table-like register set for EPF0 graphics vectors plus PBA.
- `cfgSHADOW_*`: shadow PCI config registers at `0xfffe30000000`.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO driver code that needs symbolic register offsets. Bit definitions, accessors, and register semantics are not present in this chunk and must come from other headers or call sites.

Integration role: it provides the raw ABI between the driver and ASIC register layout. The naming convention encodes hardware block, device/function/VF identity, and register purpose, allowing driver code to avoid hard-coded numeric addresses when programming PCIe/NBIO features.

Risks and study notes:

- Many constants exceed 32 bits, for example `0xfffe1030a328`; users must avoid truncating them through 32-bit register-address types unless the access path intentionally expects a reduced offset.
- Some constants are byte or halfword aligned, not always 32-bit aligned, such as `*_INTERRUPT_PIN`, `*_ARI_CNTL`, and lane equalization byte offsets. Access width matters.
- Several names intentionally alias the same address, for example MSI 32-bit/64-bit layout fields like `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA`, or `MSI_MASK_64` and `MSI_PENDING`. Consumers must choose the alias matching the configured capability layout.
- The visible file is highly repetitive and likely generated; manual edits would be error-prone. Validation should compare against the hardware register database/source generator rather than relying on visual review.
- Because the chunk starts and ends mid-file, include guards, license, earlier blocks, later VF definitions, and any generated metadata are not visible.
