# Chunk Research: chunk_e30ea718bb19_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 27031-29478

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants for BIF PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*_1_*` virtual-function namespaces. It defines field bit positions and masks only; it contains no functions, structs, enums, typedefs, variables, executable statements, direct config-space reads, direct MMIO writes, branches, loops, locks, or include structure.

The slice starts inside `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`: the earlier `LINK_CNTL2` shift definitions are in the preceding chunk, while this range contains `COMPLIANCE_DEEMPHASIS__SHIFT` and all visible `LINK_CNTL2` masks. It then completes the visible tail of the VF0 PCIe capability and extended capability region. The range fully covers generated VF1, VF2, and VF3 BIF config blocks. It starts VF4 at the `nbio_nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp` address-block marker and continues through line 29478, ending inside `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP` after the `ROLE_BASED_ERR_REPORTING_MASK`.

The visible slice has 2,130 `#define` lines: 1,063 `__SHIFT` macros and 1,067 `_MASK` macros. The count imbalance is expected because both ends cut through registers, and because the chunk begins with masks for earlier `VF0_1_LINK_CNTL2` fields whose shifts are above line 27031. There are 310 visible `//` register/comment markers and four visible `addressBlock` markers for VF1 through VF4.

## APIs And Macro Families

- The API surface is generated macro data in the form `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`.
- `VF0` coverage is the tail of a virtual-function config block: PCIe link status 2, reserved slot capability/control/status 2 fields, MSI/MSI-X, vendor-specific enhanced capability/header/scratch fields, AER status/mask/severity/capability/log fields, ATS, and ARI.
- `VF1`, `VF2`, and `VF3` are complete generated blocks in this range. Each starts with `VENDOR_ID` and `DEVICE_ID`, then standard PCI config fields, PCIe capability fields, MSI/MSI-X, vendor-specific enhanced capability fields, AER, ATS, and ARI.
- `VF4` coverage begins a generated block and includes identity, command/status, class code, revision, cache-line/latency/header/BIST, BAR1-BAR6, adapter/subsystem ID, ROM base, capability pointer, interrupt line/pin, PCIe capability list/header, and the first part of `DEVICE_CAP`.
- Standard PCI fields include `COMMAND` bits such as I/O access, memory access, bus mastering, special cycle, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits such as interrupt status, capability-list presence, DEVSEL timing, target/master aborts, system error, and parity error; and identity/class fields.
- PCIe device and link fields include payload support/size, read request size, extended tag and phantom-function controls, FLR capability/initiation, link speed/width, ASPM/power-management controls, common clock, retrain, bandwidth notification, data-link active status, completion-timeout controls, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, TLP prefix support/blocking, and link equalization/deemphasis status.
- Interrupt capability fields include MSI capability list/control, MSI message address/data/mask/pending registers, 64-bit MSI forms, MSI-X capability list/control, table BIR/offset, and PBA BIR/offset.
- Error-reporting and diagnostic fields include vendor-specific capability headers and scratch registers, AER uncorrectable status/mask/severity bits, correctable status/mask bits, ECRC generation/check capability and enables, first-error pointer, header log DWORDs, and TLP prefix log DWORDs.
- Virtualization/IOMMU-related extended capability fields include ATS capability/control (`INVALIDATE_Q_DEPTH`, page-aligned/global invalidate support, `STU`, `ATC_ENABLE`) and ARI capability/control (`ARI_NEXT_FUNC_NUM`, MFVC/ACS function groups, function group selection).

## Control Flow And Programming Model

There is no runtime control flow in this header chunk. The practical programming model is preprocessor substitution in driver code outside this file:

1. A consumer includes the NBIO 6.1 offset/header data and this shift/mask header.
2. The consumer identifies a BIF config register for the desired virtual function, usually through companion offset macros outside this chunk.
3. Field helpers or hand-written bit operations combine the `__SHIFT` and `_MASK` macros to read, preserve, update, or decode selected bits.
4. The resulting value is written back through AMDGPU config-space/MMIO access helpers outside this file, or decoded for status/error handling.

The macros represent several common control flows indirectly: PCI enumeration and resource assignment, bus mastering and memory-enable setup, interrupt routing through MSI/MSI-X, PCIe link control and status polling, FLR and transaction-pending checks, AER error masking/classification/log decoding, ATS enablement, and ARI function routing. The chunk does not define legal encodings, reset values, access permissions, write-one-to-clear behavior, or sequencing requirements for any of those flows.

## State And Data Effects

- The chunk has no mutable software state and performs no hardware access by itself.
- Its constants describe hardware-visible PCI/PCIe configuration state for NBIO/BIF virtual functions of device 0 endpoint function 0.
- Identity and enumeration state is represented by vendor/device IDs, revision/class code, header/BIST fields, BAR base-address fields, ROM base, adapter subsystem IDs, capability pointer, and interrupt line/pin fields.
- Command and status state is represented by access-enable bits, bus-master enable, interrupt disable/status, error-response controls, capability-list presence, abort/system-error/parity status, data-link state, and transaction pending state.
- PCIe device/link state is represented by payload/read-request sizing, relaxed ordering/no-snoop, extended tag, phantom functions, FLR, link speed/width, ASPM, common-clock configuration, link retraining, clock power management, link bandwidth notifications, supported speeds, compliance/deemphasis, and equalization phases.
- Interrupt state is represented by MSI/MSI-X enable bits, vector count fields, message address/data fields, per-vector masking/pending bits, MSI-X function mask, table/PBA BAR indicators, and table/PBA offsets.
- Error and diagnostic state is represented by AER status/mask/severity fields, ECRC controls, first-error pointer, full-width header/TLP-prefix log fields, and vendor-specific scratch registers.
- ATS and ARI state is represented by enhanced capability headers, invalidate queue depth, ATC enable, ARI next-function number, and ARI function-group capability/control fields.

## Dependencies And Consumers

- This file supplies field layouts only. Companion NBIO 6.1 offset/base-index headers are required to map the register names to actual BIF config-space addresses.
- The macros depend on the AMD generated register-header naming convention. Consumers often rely on token pasting, so the exact register and field token spelling is part of the API.
- Expected consumers are AMDGPU NBIO/BIF/PCIe/SR-IOV code paths that manipulate virtual-function PCI configuration registers, typically through helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()` or equivalent shift/mask operations.
- PCIe semantic dependencies are external. This chunk gives bit positions and widths, but valid values for payload size, read-request size, link speed/width, ASPM, completion timeout, OBFF, MSI vector counts, ARI function groups, ATS `STU`, and AER severity handling require PCIe specification and AMD hardware context.
- Hardware ownership and access policy are not visible here. Some fields may be read-only, write-one-to-clear, shadowed, virtualized, or controlled by firmware/hypervisor paths outside this generated header.

## Risks And Invariants

- Shift/mask pairs must remain aligned. A correct-looking mask with a wrong shift, or the reverse, would silently program or decode the wrong PCIe config bits.
- Namespace selection is critical. `VF1`, `VF2`, `VF3`, and `VF4` blocks are mechanically similar, and the preprocessor cannot prevent using a `VF2` field macro with a `VF3` register address.
- The generated API includes double `MASK` names where the hardware field name already ends in `MASK`, for example AER mask registers such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Tooling must distinguish the register/field name from the generated `_MASK` suffix.
- Reserved fields such as slot capability/control/status 2 `RESERVED` masks document occupied bit ranges but should not be treated as ordinary writable feature fields without external hardware guidance.
- Full-width masks such as BAR base address, MSI masks/pending bits, AER header logs, and TLP prefix logs all use `0xFFFFFFFFL` but have different semantics. Consumers should not infer access mode or clearing behavior from width alone.
- Write-sensitive fields are present: BARs, command access enables, bus mastering, interrupt disable, MSI/MSI-X enables, FLR initiation, link retraining, completion-timeout controls, AER masks/severity, ATS `ATC_ENABLE`, and ARI controls. Read-modify-write code must preserve unrelated fields.
- Multi-bit fields expose storage width, not legal encodings or units. Bad values can produce undefined or hardware-specific PCIe behavior even when they fit within the mask.
- Address-block comments are generated grouping metadata. They are not C scopes, not namespaces, and do not constrain macro visibility.

## Unresolved Cross-Chunk References

- Lines before 27031 contain the beginning of `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`, including most `LINK_CNTL2` shift definitions. This chunk starts with only `COMPLIANCE_DEEMPHASIS__SHIFT` and the masks for the register.
- Earlier chunks contain the rest of the VF0 standard PCI and PCIe capability layout before `LINK_CNTL2`; this chunk only covers the VF0 tail.
- Lines after 29478 complete `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP`, including the remaining masks for captured slot power and FLR capability, then continue into VF4 device control/status, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- Companion NBIO 6.1 offset/base-index headers are needed to resolve actual register addresses for all macros described here.
- Driver code outside this generated header is needed to resolve access widths, reset defaults, read-only/write-clear semantics, SR-IOV virtualization policy, legal values, polling/timeout rules, and required ordering around FLR, link training, MSI/MSI-X, AER, ATS, and ARI programming.
