# Chunk Research: chunk_15da81e59173_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 24759-27185

## Scope

This chunk is a generated-style AMD NBIO register shift/mask header segment. It contains only C preprocessor constants, no functions, types, storage, or executable statements. The visible API is the set of `#define` names that describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for PCI configuration and PCIe capability registers under `BIF_CFG_DEV0_EPF0_VF*_0`.

The chunk covers:

- Tail of `BIF_CFG_DEV0_EPF0_VF7_0_STATUS`, then most of the remaining VF7 PCI/PCIe capability mask definitions.
- Complete VF8 and VF9 macro blocks from `VENDOR_ID` through router data registers.
- Beginning of VF10 macro blocks from `VENDOR_ID` through the shift half of `DEVICE_CAP2`.

## API Surface

The API is macro-only. Consumers are expected to combine these constants with register reads/writes from companion AMDGPU register access code and address headers.

Primary naming pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

Visible VF instances:

- `VF7`: begins mid-`STATUS` at line 24759 and continues through `RTR_DATA2` at lines 25439-25446.
- `VF8`: full repeated block from `VENDOR_ID` at line 25447 through `RTR_DATA2` at lines 26161-26168.
- `VF9`: full repeated block from `VENDOR_ID` at line 26169 through `RTR_DATA2` at lines 26883-26890.
- `VF10`: starts at `VENDOR_ID` at line 26891 and reaches only `DEVICE_CAP2` shift definitions by line 27185.

Major register groups exposed:

- Standard PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1..6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields for VF7-VF9: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data, mask/pending variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability and AER fields for VF7-VF9: vendor-specific capability headers/data, advanced error reporting capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, TLP prefix logs, ARI capability/control/list, router enhanced capability list, and router data registers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the declaration order of macro blocks, which mirrors PCI configuration-space layout and repeats the same layout per virtual function.

Within each register block, definitions generally follow this order:

1. All field `__SHIFT` constants for that register.
2. All corresponding `_MASK` constants for the same fields.
3. A `//BIF_CFG...` comment introducing the next register block.

This ordering matters for human/generated diff readability but has no preprocessor dependency: each macro is independent and can be referenced after the header is included.

## State And Data Model

The represented state is hardware register state, not software-owned memory.

- `COMMAND` and `DEVICE_CNTL*` fields represent writable/controllable PCIe state such as memory access, bus mastering, error reporting enables, relaxed ordering, payload size, read request size, FLR initiation, completion timeout controls, ARI forwarding, atomic operation controls, LTR, OBFF, and TLP prefix behavior.
- `STATUS`, `DEVICE_STATUS*`, `LINK_STATUS*`, and AER status fields represent observed or latched device/link/error state such as parity/system errors, pending transactions, link training, negotiated link width/speed, correctable and uncorrectable error bits, and emergency power reduction indicators.
- `DEVICE_CAP*`, `LINK_CAP*`, MSI/MSI-X capability, ARI, router, and vendor-specific blocks represent advertised capabilities and table/vector geometry.
- `BASE_ADDR_*`, `ROM_BASE_ADDR`, MSI addresses/data, MSI-X table/PBA offsets, header logs, and TLP prefix logs expose address, offset, payload, or log fields as full-width or bitfield masks.

The masks are literal constants with `L` suffixes. Some are 8/16-bit logical PCI fields, but many are 32-bit masks such as `0xFFFFFFFFL`, `0xFFFFF800L`, or AER masks. Consumers must use a type wide enough for the mask value on their target compiler and avoid signed-extension assumptions.

## Dependencies

Direct dependencies in this chunk are limited to the C preprocessor. There are no included headers, functions, structs, or enum dependencies inside the range.

External dependencies are implied:

- Register address/offset definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are expected in companion AMD ASIC register headers, typically the corresponding offset header for NBIO 4.3.0.
- Callers need AMDGPU/DRM MMIO or PCI config access helpers to read/modify/write the actual registers.
- Consumers must pair each `_MASK` with the matching `__SHIFT` for field extraction or insertion.
- The macro names are part of a generated hardware-interface contract; renaming or deduplicating the repeated VF blocks would break existing include users.

## Risks

- Boundary truncation: this chunk starts after the first four `VF7_0_STATUS` shift definitions and ends before any `VF10_0_DEVICE_CAP2` mask definitions. A merged per-file analysis must not treat either boundary register as complete from this chunk alone.
- Repetition risk: VF7, VF8, and VF9 mostly repeat the same register layout. Copy-generation errors would be hard to spot manually because the values are nearly identical across virtual functions.
- Mask/shift pairing risk: consumers using a mask from one VF/register with a shift from another may compile cleanly but access the wrong field.
- Width/sign risk: constants with high bits set, especially AER masks and `0xFFFFFFFFL`, should be handled with unsigned-compatible types in consumers.
- Hardware semantic risk: writable control bits such as `INITIATE_FLR`, `LINK_DIS`, `RETRAIN_LINK`, interrupt enables, MSI/MSI-X controls, and AER masks can alter PCIe behavior if used in read-modify-write paths without preserving reserved bits.
- Generated-header maintenance risk: manual edits in this file can diverge from the ASIC register source of truth and from companion offset headers.

## Unresolved Cross-Chunk References

- Lines before 24759 contain the start of the VF7 config block, including `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the first `STATUS` shifts: `IMMEDIATE_READINESS`, `INT_STATUS`, `CAP_LIST`, and `PCI_66_CAP`.
- Lines after 27185 contain the `VF10_0_DEVICE_CAP2` masks that correspond to the visible shift definitions at lines 27166-27185, followed by `VF10_0_DEVICE_CNTL2` and likely the rest of the VF10 MSI/MSI-X/AER/ARI/router blocks.
- The VF7, VF8, VF9, and VF10 register addresses are not in this chunk; they must be resolved from the adjacent register offset header or earlier/later parts of the same generated register set.
- Higher-level usage patterns are not visible here. Any determination of which fields are read-only, write-one-to-clear, or reserved must come from hardware documentation or driver call sites using these macros.
