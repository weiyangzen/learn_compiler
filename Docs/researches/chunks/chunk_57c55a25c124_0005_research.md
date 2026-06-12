# Chunk Research: chunk_57c55a25c124_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 11804-14999

## Scope

This chunk is a generated AMD NBIO 2.3 register-default header region. It contains preprocessor constants only: `#define <register>_DEFAULT <reset-value>`. There are no C functions, structs, inline helpers, conditionals, or executable statements in this range.

The range covers 2,719 default-value macros across memory-mapped and configuration-space views of NBIF/BIF/RCC/PCIe register blocks. The dominant content is SR-IOV virtual-function register defaults followed by PCIe configuration-space defaults for upstream/downstream/root endpoint-facing blocks.

## APIs And Exposed Constants

The public surface in this chunk is the macro namespace consumed by AMDGPU/NBIO code and generated register access tables. Main macro families:

- `mmBIF_BX_DEV0_EPF0_VF*_..._DEFAULT` and `mmRCC_DEV0_EPF0_VF*_..._DEFAULT`: memory-mapped defaults for EPF0 virtual functions, visible here from the tail of `VF23` through `VF30`.
- `cfgBIF_BX_DEV0_EPF0_VF*_..._DEFAULT` and `cfgRCC_DEV0_EPF0_VF*_..._DEFAULT`: configuration-space aliases/defaults for EPF0 virtual functions, `VF0` through `VF30`.
- `cfgPSWUSCFG0_1_..._DEFAULT`: PCIe upstream switch/configuration defaults.
- `cfgBIF_BX_PF0_MM_*_DEFAULT`: PF0 indirect index/data defaults.
- `cfgSUM_*_DEFAULT`: BIF switch upstream summary/index/data defaults.
- `cfgBIF_CFG_DEV0_SWDS1_..._DEFAULT`: downstream switch/device PCI config defaults.
- `cfgBIF_CFG_DEV0_EPF0_1_..._DEFAULT`: endpoint function 0 PCI config defaults, including SR-IOV and GPUIOV vendor-specific fields.
- `cfgBIF_CFG_DEV0_EPF1_1_..._DEFAULT`: endpoint function 1 PCI config defaults; this block continues past line 14999.

Most macros default to `0x00000000`. Meaningful repeated non-zero defaults include:

- VF doorbell aperture control: `*_DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is `0x00000100`.
- VF MSI-X vector control: `*_GFXMSIX_VECT[0-3]_CONTROL_DEFAULT` is `0x00000001`, while vector address/data and PBA defaults remain zero.
- PCI identity/capability fields: AMD vendor ID `0x00001002`, EPF0 device ID `0x00007310`, EPF1 device ID `0x0000ab38`, adapter IDs `0x73101002` and `0xab381002`, interrupt line `0x000000ff`, and interrupt pins `1` or `2`.
- PCIe capability defaults: examples include capability-list pointers such as `0x00006400`, `0x0000a000`, `0x0000c000`, enhanced-capability list encodings such as `0x11000000`, `0x14000000`, `0x20020000`, `0x24000000`, `0x25000000`, `0x27000000`, `0x2a010019`, `0x41010025`, and `0x44010026`.
- Link/equalization defaults: lane equalization values appear as `0x00007f7f`, `0x00007f00`, `0x000000ff`, or `0x000000f0` depending on block and generation-specific capability.
- Error reporting defaults: uncorrectable error masks/severity and correctable error masks are preset in PCIe AER blocks, commonly `0x00400000`, `0x04400000`, `0x00440010`, and `0x00006000`.
- GPUIOV EPF0 vendor-specific offsets default to `0x0012000c`; per-VF framebuffer fields and scheduler/mailbox data words default to zero.

## Control Flow

There is no runtime control flow in the chunk. Ordering is declarative and follows generated hardware address-block order:

1. The chunk begins in the middle of the `VF23` BIFPFVFDEC1 default block, completing mailbox/HDP/doorbell-related defaults.
2. It emits `VF23` RCC MSI-X defaults and then full memory-mapped VF blocks for `VF24` through `VF30`.
3. It repeats the VF register pattern through configuration-space macro families for `VF0` through `VF30`.
4. It switches to PCIe config blocks: upstream `PSWUSCFG0`, PF0 indirect registers, summary registers, downstream `SWDS1`, endpoint function `EPF0`, and the beginning of endpoint function `EPF1`.

The only sequencing dependency is include-time macro availability: code that includes this header can reference the macro constants after preprocessing. There are no side effects.

## State Represented

The macros encode reset/default state for NBIO/NBIF PCIe and virtualization hardware:

- Per-VF MMIO indexing state: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI` default to zero.
- Per-VF RCC status/config state: error logs, doorbell aperture enable, memory size, reserved config, and IOV function identifier default to zero.
- Per-VF BIF state: bus-master status, atomic error log, selected-ring GPA doorbell base/control, HDP coherency flush request/done controls, transaction-pending status, LUT bypass, mailbox transmit/receive data words, mailbox interrupt control, and VM/HV mailbox defaults.
- Per-VF MSI-X state: four GFX MSI-X vectors per VF with zero address/data and vector control reset to `1`.
- PCIe config-space identity and capability state: standard header fields, BARs, PM, PCIe, MSI/MSI-X, VC, serial number, AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY, margining, CCIX/ESM, and vendor-specific GPUIOV registers.

## Dependencies

This header depends only on the C preprocessor. It does not include other files in this range, but the macro names are coupled to companion generated headers for the same ASIC/register block, typically address and mask/shift headers with the same register stem and without the `_DEFAULT` suffix.

Consumers are expected to know whether they need `mm*` register access defaults or `cfg*` PCI configuration defaults. The generated names encode hardware topology (`DEV0`, `EPF0`/`EPF1`, `VF*`, `PF0`, `SWDS1`, `PSWUSCFG0`) rather than providing a typed API.

## Risks

- The chunk starts inside the `VF23` memory-mapped BIFPFVFDEC1 block, so a standalone reader can miss that the first lines are the continuation of an address block declared before line 11804.
- The chunk ends inside the `EPF1` PCI config block after `PCIE_LANE_3_EQUALIZATION_CNTL_DEFAULT`; lanes 4-15 and later EPF1 capability defaults are outside this range.
- Generated macro names are long and highly repetitive. Manual edits are high risk because off-by-one VF numbering, prefix swaps (`mm` vs `cfg`), or copied default values could silently change hardware reset assumptions.
- Many defaults are zero, but the non-zero capability-list, interrupt, link, AER, lane equalization, SR-IOV, and GPUIOV values are semantically important. Treating the region as "all zeros" would be incorrect.
- The same conceptual VF registers appear in both memory-mapped and config-space macro families. Downstream code must use the prefix expected by its register access path.

## Unresolved Cross-Chunk References

- Preceding chunk: contains the start of the `VF23` BIFPFVFDEC1 address block and likely the same generated pattern for earlier memory-mapped VFs. The first line here is not an address-block boundary.
- Following chunk: contains the remainder of `cfgBIF_CFG_DEV0_EPF1_1_*` after line 14999, including the rest of lane equalization and later PCIe extended capability defaults.
- Companion generated files are needed to resolve register offsets, bit fields, and masks for these `_DEFAULT` constants. This chunk only provides reset values.
- Runtime use sites in AMDGPU/NBIO initialization or validation code are outside this header; this chunk alone does not show which defaults are programmed, compared, or left as hardware reset state.
