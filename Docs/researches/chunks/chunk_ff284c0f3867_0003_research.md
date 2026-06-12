# Chunk Research: chunk_ff284c0f3867_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 4992-7551

## Scope and Role

This chunk is a generated AMD NBIO 4.3.0 register offset header segment. It contains preprocessor `#define` constants only: there are no functions, structs, enums, local variables, executable statements, or include directives in the requested range.

The visible API is a set of global register-address and register-index macros for NBIO/NBIF, PCIe, BIF, RCC, endpoint-function, root-complex, and SR-IOV virtual-function configuration spaces. The range contains 2,264 `#define` lines: 1,156 `cfg...` absolute configuration-space addresses and 1,108 `reg...` register-index macros plus their `_BASE_IDX` companions. The chunk starts in the middle of the `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` PCI configuration-space block and ends in the middle of the `regBIF_CFG_DEV0_EPF0_VF0_*` block.

## Visible APIs and Register Surface

- Lines 4992-5053 complete the tail of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` after the standard PCI header BAR fields. Visible VF11 addresses cover CardBus CIS pointer, adapter/ROM/capability/interrupt fields, PCIe capability, device/link capability/control/status pairs, MSI/MSI-X registers, vendor-specific extended capability, advanced error reporting, TLP prefix logs, and ARI capability/control.
- Lines 5054-5381 define complete absolute config-address blocks for `cfgBIF_CFG_DEV0_EPF0_VF12_0_*`, `VF13`, `VF14`, and `VF15`, each with base addresses `0xfffe1030c000` through `0xfffe1030f000`. These four blocks expose the same VF PCI configuration layout as VF11: vendor/device IDs, command/status, class code bytes, six BARs, interrupt bytes, PCIe caps, MSI/MSI-X, vendor-specific extended caps, AER/header/TLP logs, and ARI.
- Lines 5382-6421 define repeated per-VF BIF/RCC absolute-address blocks for VF0 through VF15. Each VF uses a `0xd0000000 + VF * 0x80000` base pattern and supplies:
  - `cfgBIF_BX_DEV0_EPF0_VF*_BIFPFVFDEC1` addresses for BME status, atomic error log, doorbell self-ring GPA aperture controls, HDP coherency flush/invalidate controls, GPU HDP flush request/done, BIF transaction pending, GFX address LUT bypass, mailbox transmit/receive dwords, mailbox control/interrupt control, and VM/HV mailbox.
  - `cfgBIF_BX_DEV0_EPF0_VF*_SYSPFVFDEC` indirect MM index/data/index-high addresses.
  - `cfgRCC_DEV0_EPF0_VF*_BIFPFVFDEC1` RCC error log, doorbell aperture enable, config memory size/reserved, and IOV function identifier addresses.
  - `cfgRCC_DEV0_EPF0_VF*_BIFDEC2` GFX MSI-X vector table addresses for vectors 0-3 plus the MSI-X PBA.
- Lines 6422-6587 define `regPCIEP_*`, `regPSWUSP0_*`, and related register indices for the `nbio_pcie0_pswusp0_pciedir_p` port block. These include PCIe port reserved/scratch/control, requester ID, lane status, RX control and expected sequence number, physical/transaction error injection, NAK counter, link-control/training/width/speed/state registers, straps, L1 PM substates, BCH ECC, equalization coefficient controls, TX sequence/replay/ack-latency controls, TX credit advertisement/init/status, and flow-control registers for posted, non-posted, completion, and VC1 traffic.
- Lines 6588-6897 define the `nbio_pcie0_pciedir` `regPCIE_*` block. It covers PCIe controller and bus controls, RX NAK counters, AER mask, LC state/status registers, write-protect control, last received/transmitted TLP logs, I2C register access, SDP attributes, performance counter controls and counts across TXCLK1-TXCLK10, strap registers, PRBS control/status/bit/error counters for lanes 0-15, software reset command/control registers, CPM controls, SMN aperture IDs, lane counter control, SMU interrupt-pin sharing indicators, PCIe programming master/slave controls, RX margining settings, TX tracking, HIP registers, and SMU fenced registers.
- Lines 6898-6923 define `regPSWUSCFG0_*` bridge/secondary bus configuration indices plus `regPCIE_LC_RXRECOVER_RXSTANDBY_CNTL`.
- Lines 6924-6959 define `regBIF_CFG_DEV0_RC_*` root-complex config-space indices for secondary/subordinate bus, IO/memory/prefetchable windows, slot capability/control/status, and SSID capability.
- Lines 6960-7487 define a large `regBIF_CFG_DEV0_EPF0_*` endpoint-function config-space block. It includes standard PCI header fields, vendor/PMI/PCIe capability headers, device/link caps and control/status, MSI/MSI-X, vendor-specific capabilities, virtual-channel capability/resource registers, device serial number, AER logs, resizable BAR and VF resizable BAR capabilities, power budget, DPA, secondary PCIe capability, per-lane equalization and lane error status, SR-IOV capability/control/status/VF BARs/VF stride/device ID, data-link feature and 16 GT PHY capability registers, PCIe margining lane controls/status, and 32 GT link capability/control/status.
- Lines 7488-7551 begin `regBIF_CFG_DEV0_EPF0_VF0_*`, the indexed VF0 config-space equivalent. The visible portion covers IDs, command/status, class code/header bytes, six BARs, CIS/adapter/ROM/cap pointer, interrupt bytes, PCIe capability header, device capability, and the first device control/status register index.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by `// addressBlock` and `// base address` comments.

The implicit use flow is compile-time constant selection. Driver code includes this header, chooses a `cfg...` absolute address or `reg...` register index macro, and passes that constant to AMDGPU/NBIO register access helpers. For `reg...` macros, the adjacent `_BASE_IDX` macro selects the register base aperture used by the helper layer; all visible `_BASE_IDX` values in this range are `5`.

## State and Data Model

- The chunk models hardware register locations, not software-owned mutable state.
- `cfg...` values are absolute configuration-space addresses. The VF PCI config blocks use byte-granular offsets for 8-bit and 16-bit PCI config fields, while some overlapping PCI encodings intentionally share addresses, such as `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` in the MSI layout.
- `reg...` values are register indices rather than the full comments' base addresses. They are paired with `_BASE_IDX` constants, making the actual access path dependent on external register-helper logic and base-index tables.
- Many names encode PCIe architectural concepts: standard config headers, PCIe capability structures, MSI/MSI-X, AER, ARI, SR-IOV, virtual channels, resizable BARs, lane equalization, 16 GT/32 GT link features, margining, flow-control credits, PRBS diagnostics, and software reset controls.
- VF repetition is a major invariant. VF0-VF15 BIF/RCC absolute blocks repeat the same register set at `0x80000` address spacing; VF12-VF15 config-space blocks repeat the same `0x1000` spacing pattern used by adjacent VF config blocks.
- The endpoint-function indexed register block maps multiple PCI config fields onto shared dword indices. Consumers must combine these offsets with matching shift/mask headers or helper macros to access sub-dword fields correctly.

## Dependencies

- This file's include guard, license, and earlier/later address blocks are outside or partly outside the requested line range.
- Consumers depend on AMDGPU register access helpers that understand NBIO base indices, indirect MM index/data pairs, and the distinction between `cfg...` absolute addresses and `reg...` indexed addresses.
- Bitfield definitions are not present here. Correct sub-field packing/extraction requires matching generated shift/mask headers for NBIO 4.3.0 or PCI config helpers that know field widths and positions.
- Runtime code that programs PCIe link training, power management, SR-IOV, MSI/MSI-X, HDP coherency flushing, doorbell apertures, mailbox traffic, software reset, PRBS, or margining is elsewhere in the AMDGPU driver.
- The source of truth for address validity and access semantics is the AMD hardware register database or generated register spec. This chunk does not encode access width, read/write permissions, reset values, side effects, or polling requirements.

## Risks and Invariants

- Boundary risk: line 4992 starts after the `VF11` block header and after the beginning of the VF11 config-space fields. A local-only parser sees the tail of VF11 without `VENDOR_ID`, `DEVICE_ID`, command/status, class, and BAR definitions that appear before this chunk.
- Boundary risk: line 7551 ends before the rest of `regBIF_CFG_DEV0_EPF0_VF0_*`, so VF0 link, MSI/MSI-X, AER, ARI, and other config-space indices continue in the following chunk.
- Macro namespaces are global. Including an incompatible ASIC generation or mixing `cfg...` and `reg...` constants in the wrong helper path can silently target the wrong hardware address.
- Several PCI fields intentionally alias the same byte or dword address because they are subfields of the same PCI config register or alternate 32-bit/64-bit capability layouts. Scripts must not treat duplicate numeric values as duplicate macro bugs without checking the PCI structure.
- The repeated VF blocks are highly regular, so a generator or copy error can be hard to detect by inspection. Invariants visible here include fixed VF spacing and identical register suffix sets across VF0-VF15 BIF/RCC blocks.
- `_BASE_IDX` is part of the register API. Dropping it when porting these constants to another access layer can route reads/writes through the wrong register aperture.
- Names such as reset, error injection, HDP flush, mailbox, AER status, PRBS clear/status, and MSI-X vector control imply side effects in hardware, but this header gives no sequencing or access-mode constraints. Callers must rely on consumer code and hardware documentation.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `VF11` address-block comment and the first part of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*`.
- The next chunk is needed to complete `regBIF_CFG_DEV0_EPF0_VF0_*` after `DEVICE_STATUS`, including the remaining VF0 PCIe capability and extended capability indices.
- Earlier chunks contain file-level guard context and earlier NBIO address blocks that may define base-index conventions used by this range.
- Later chunks likely continue indexed VF config blocks for additional VFs, needed to verify that the `regBIF_CFG_DEV0_EPF0_VF*_*` pattern matches the absolute `cfg...` VF blocks.
- Matching shift/mask headers and AMDGPU call sites are outside this chunk; they are required to resolve bit-level semantics, register access widths, read/write side effects, and runtime sequencing.
