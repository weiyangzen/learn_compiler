# Chunk Research: chunk_d0316c4fedc4_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 34253-36678

## Scope

This chunk is a generated-style AMD NBIO 7.4 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and matching terminal `_MASK` definitions grouped by generated `//BIF_CFG_*` register comments. There are no functions, structs, enums, variables, branches, loops, or direct register reads/writes in this line range.

The slice covers 2,426 source lines, including 2,138 `#define` lines: 1,061 `__SHIFT` constants and 1,077 terminal `_MASK` constants. It starts in the middle of `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2` after that register's shift definitions, completes the rest of the `VF4_0` PCIe virtual-function capability block, then covers complete generated blocks for `VF5_0` and `VF6_0`, and ends inside `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST`.

## APIs And Macro Surface

The exported API is a flat preprocessor namespace. The visible macro names follow:

- `BIF_CFG_DEV0_EPF0_VF4_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF4_0_<REGISTER>__<FIELD>_MASK` for the tail of virtual function 4.
- `BIF_CFG_DEV0_EPF0_VF5_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF5_0_<REGISTER>__<FIELD>_MASK` for a full virtual function 5 PCI/PCIe configuration surface.
- `BIF_CFG_DEV0_EPF0_VF6_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF6_0_<REGISTER>__<FIELD>_MASK` for a full virtual function 6 PCI/PCIe configuration surface.
- `BIF_CFG_DEV0_EPF0_VF7_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF7_0_<REGISTER>__<FIELD>_MASK` for virtual function 7 through the start of its ATS enhanced capability list.

The `VF4_0` portion begins with the mask half of `DEVICE_CAP2`, then defines `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot 2 placeholders, MSI/MSI-X registers, vendor-specific enhanced capability fields, Advanced Error Reporting fields, header/TLP-prefix logs, ATS capability/control, and ARI capability/control. Its major anchors include `LINK_STATUS2` at line 34327, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` at line 34439, `PCIE_ATS_ENH_CAP_LIST` at line 34622, and `PCIE_ARI_CNTL` at line 34655.

The `VF5_0` and `VF6_0` portions repeat a full PCI configuration and PCIe capability model. They include vendor/device IDs, command/status, revision and class-code fields, cache/latency/header/BIST fields, BARs 1-6, adapter ID, ROM base, capability pointer, interrupt line/pin, PCIe capability list and capability registers, device/link capability-control-status registers, device/link/slot 2 registers, MSI/MSI-X tables and masks, vendor-specific capability data, AER status/mask/severity/control/logging fields, ATS, and ARI. `VF5_0` starts at line 34665 and its `DEVICE_CAP2` starts at line 34918; `VF6_0` starts at line 35349 and its `DEVICE_CAP2` starts at line 35602.

The `VF7_0` portion starts at line 36033 and proceeds through the same generated PCI and PCIe groups up to `PCIE_ATS_ENH_CAP_LIST`. The chunk ends at line 36678 after `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST__CAP_ID_MASK`; the `CAP_VER_MASK`, `NEXT_PTR_MASK`, and subsequent ATS/ARI groups continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. Its operational behavior is compile-time macro substitution. External AMDGPU code can combine a register value with a visible `_MASK` constant and the matching `__SHIFT` constant to extract, test, or update a field.

The generated layout is regular:

1. A `//BIF_CFG_*` comment names the register.
2. The register's field `__SHIFT` macros are emitted in bit-position order.
3. The matching field `_MASK` macros follow in the same field order.
4. The next `//BIF_CFG_*` comment starts a new register group.

Any runtime sequencing is implied by the hardware domains represented here, not implemented here. Call sites outside this header may use these macros while configuring PCI command bits, BAR apertures, PCIe device/link control, MSI/MSI-X interrupt delivery, AER error reporting, ATS translation caching, ARI function routing, or status/log extraction.

## State And Data Semantics

This header owns no mutable software state. The state described by these constants lives in NBIO PCI/PCIe configuration registers for AMD GPU SR-IOV-style virtual functions under `DEV0_EPF0`.

Important visible state domains include:

- Basic PCI identity and command/status state for `VF5_0`, `VF6_0`, and `VF7_0`: vendor/device IDs, class/revision fields, command enables, parity/SERR behavior, interrupt disable, and status bits.
- PCI BAR and adapter identity state: six base-address register fields, adapter ID, ROM base address, capability pointer, and interrupt line/pin fields.
- PCIe device and link state: max payload, max read request, relaxed ordering, no-snoop, FLR initiation, link speed/width, link retraining, common clock, bandwidth notifications, link status, and 8 GT/s link-equalization status in the `*_LINK_STATUS2` groups.
- Extended PCIe feature state: completion-timeout support/control, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, OBFF, ten-bit tags, TLP-prefix controls, and emergency power reduction fields in `DEVICE_CAP2` and `DEVICE_CNTL2`.
- Interrupt state: MSI capability/control, message address/data, per-vector mask/pending fields, MSI-X table/PBA descriptors, and MSI-X function mask/enable bits.
- Vendor-specific and capability-chain metadata: enhanced capability IDs, capability versions, `NEXT_PTR` fields, vendor-specific header/data, ATS enhanced capability metadata/capability/control, and ARI enhanced capability/capability/control fields.
- AER state: uncorrectable error status/mask/severity for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast-blocked TLP, atomic-op egress blocked, and TLP-prefix blocked errors; correctable error status/mask fields; AER control bits; captured TLP header logs; and TLP prefix logs.

The constants do not encode access mode, reset value, write-one-to-clear behavior, reserved-bit preservation rules, legal enumerations, or required programming order. Those semantics must be resolved from the matching register address headers, generated register documentation, hardware manuals, and AMDGPU call sites.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become useful when paired with:

- The matching NBIO 7.4 register address header that defines offsets or indexed addresses for the `BIF_CFG_DEV0_EPF0_VF*_0_*` registers.
- AMDGPU register access helpers and generic bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or equivalent local macros.
- PCI/PCIe architectural semantics for configuration space, capabilities, MSI/MSI-X, Advanced Error Reporting, ATS, ARI, link training/status, and SR-IOV virtual-function layout.
- Neighboring chunks of this generated header, because this slice begins and ends in the middle of register groups and sits inside a much larger repeated virtual-function macro sequence.

## Risks

- The chunk starts mid-register. Lines immediately before 34253 contain the `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2` comment and all of that register's shift definitions, so this slice alone shows only the mask half of `DEVICE_CAP2`.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST` continues after line 36678 with `CAP_VER_MASK`, `NEXT_PTR_MASK`, and then later ATS capability/control and ARI groups.
- The virtual-function blocks are highly repetitive. A call site can compile while accidentally mixing a `VF5_0`, `VF6_0`, or `VF7_0` mask with a different VF register address because these are untyped C macros.
- Status, mask, and severity names are adjacent in the AER macro namespace. Confusing `*_ERR_STATUS`, `*_ERR_MASK`, and `*_ERR_SEVERITY` fields can change whether errors are observed, masked, cleared, or classified.
- Some field names themselves end in `MASK`, producing macro names such as `...ERR_MASK__..._MASK`. String-based tooling that counts or transforms masks by substring can overcount or rewrite the wrong token unless it checks terminal macro suffixes.
- The macros expose raw bit positions only. Write paths must preserve reserved bits and must follow hardware sequencing for FLR, link controls, MSI/MSI-X enablement, ATS enablement, ARI forwarding, and AER status clearing.
- Capability-list `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields are layout metadata in normal PCIe capability structures. Treating them as ordinary writable control fields would be unsafe unless a hardware-specific path explicitly allows it.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2`, including its register comment and shift macros, is above line 34253.
- Earlier chunks are needed to see the full start of the `VF4_0` PCI/PCIe configuration surface and to compare it against the complete `VF5_0` and `VF6_0` repetitions in this slice.
- Next chunk: the remainder of `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST`, plus `VF7_0` ATS capability/control, ARI capability/control, and any later virtual-function register blocks continue after line 36678.
- Register offset/address definitions are outside this `*_sh_mask.h` chunk, so this report cannot map these field macros to concrete MMIO/config-space addresses.
- Runtime users are outside this chunk. Any real control flow for PCIe setup, VF initialization, AER handling, MSI/MSI-X setup, ATS/ARI enablement, or link-status interpretation must be resolved in AMDGPU NBIO/PCIe source files and the matching generated address headers.
