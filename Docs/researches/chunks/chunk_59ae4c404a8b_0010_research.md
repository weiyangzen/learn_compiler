# Chunk Research: chunk_59ae4c404a8b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 22339-24758

## Scope

This chunk is a generated AMD NBIO 4.3.0 register field-mask header slice for NBIF/BIF PCI configuration-space virtual-function registers. It exports preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. There are no C functions, structs, enums, branches, loops, storage objects, locks, or direct register accesses in this range.

The range starts inside the VF3 AER uncorrectable-error status register, at `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS__CPL_TIMEOUT_STATUS__SHIFT`. It then completes the rest of the visible VF3 AER/log/ARI/RTR tail, covers full generated blocks for VF4, VF5, and VF6, and starts VF7 through the first four `STATUS` shift macros. The chunk contains 2,142 `#define` entries, split evenly into 1,071 shift macros and 1,071 mask macros.

## Exported APIs and Macro Families

- `BIF_CFG_DEV0_EPF0_VF3_*` macros in this chunk cover the tail of VF3: the later uncorrectable AER status shifts and masks, uncorrectable error mask/severity fields, correctable status/mask fields, AER capability/control, four PCIe header log dwords, four TLP prefix log dwords, ARI enhanced capability header/capability/control, RTR enhanced capability header, and RTR timing data registers.
- `BIF_CFG_DEV0_EPF0_VF4_*`, `BIF_CFG_DEV0_EPF0_VF5_*`, and `BIF_CFG_DEV0_EPF0_VF6_*` each define a complete repeated virtual-function BIF config block under their address-block comments. Each block covers identity, command/status, class code bytes, header/BIST, BARs, subsystem adapter ID, ROM BAR, capability pointer, interrupt/min/max latency fields, PCIe capability structures, MSI/MSI-X, vendor-specific enhanced capability, AER, header/TLP-prefix logs, ARI, and RTR timing data.
- `BIF_CFG_DEV0_EPF0_VF7_*` begins at the `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` address-block marker. This chunk includes VF7 `VENDOR_ID`, `DEVICE_ID`, the full `COMMAND` field set, and only the opening `STATUS` shifts through `PCI_66_CAP`.
- Standard PCI config macros include `COMMAND` bits for I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits for readiness, interrupt status, capability-list presence, DEVSEL timing, abort/system-error/parity conditions; class/revision/header/BIST fields; BAR and ROM base-address masks; subsystem adapter ID fields; and interrupt line/pin/min/max latency bytes.
- PCIe capability macros include capability-list headers, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2. These expose payload/read-request sizing, phantom functions, extended tags, error-reporting enables, FLR capability/initiation, ASPM, link speed and width, retraining, data-link activity, bandwidth notification, completion-timeout controls, atomic operation controls, LTR/OBFF, 10-bit tags, TLP prefix support/blocking, supported link speeds, SKP ordered-set controls, crosslink bits, and deemphasis/compliance controls.
- Interrupt capability macros cover MSI and MSI-X structures: capability headers, MSI enable and multiple-message fields, 64-bit capability, per-vector masking, MSI message address/data/mask/pending registers, MSI-X table size/function mask/enable, MSI-X table BIR/offset, and PBA BIR/offset.
- Error-reporting and diagnostic macros cover vendor-specific enhanced capability headers and scratch registers, AER uncorrectable status/mask/severity fields, correctable status/mask fields, AER capability/control bits for ECRC and multi-header logging, header log dwords, TLP prefix log dwords, and RTR timing data.
- ARI macros cover enhanced capability list fields, MFVC/ACS function-group capability bits, next-function number, MFVC/ACS enable bits, and ARI function-group selection. No ATS macro family is visible in this NBIO 4.3.0 slice.

## Control Flow and Programming Model

This chunk has no executable control flow. The effective programming model is a generated hardware-layout API consumed by driver code elsewhere:

- Callers combine a companion register offset/base-index macro with these field constants to read, update, or decode PCI config-space shadow registers for the selected VF instance.
- Field writes are normally built by shifting a value by `*_SHIFT`, masking with `*_MASK`, and merging it into a read-modify-write value while preserving unrelated bits.
- Field reads mask the register value with `*_MASK` and shift it back by `*_SHIFT`.
- PCI enumeration/resource flows are represented by vendor/device IDs, class code, BAR/ROM base-address fields, command/status bits, capability pointers, and interrupt line/pin fields.
- PCIe setup flows are represented by device/link capability and control fields such as payload size, read-request size, relaxed ordering/no-snoop, FLR, link retraining, ASPM, link speed/width, completion timeout, atomic operations, LTR/OBFF, 10-bit tags, and TLP prefix controls.
- Interrupt setup flows are represented by MSI/MSI-X capability fields, vector count and enable bits, message address/data registers, mask/pending bits, and MSI-X table/PBA descriptors.
- Error handling flows are represented by AER status/mask/severity registers, ECRC enable/check controls, first-error pointer, correctable/uncorrectable error fields, and diagnostic header/TLP-prefix logs.

## State Represented

- Identity and enumeration state: vendor ID, device ID, revision, programming interface, subclass, base class, header type, BIST capability/start/completion, capability pointers, and enhanced capability headers.
- Resource mapping state: BAR1-BAR6 base addresses, ROM base address, CardBus CIS pointer, subsystem adapter vendor/device ID, and PCI interrupt line/pin/grant/latency bytes.
- Command/status state: I/O and memory access enables, bus mastering, parity/SERR behavior, interrupt disable/status, capability-list presence, readiness, target/master aborts, system-error signaling, parity detection, transaction pending, and DRS signaling.
- PCIe device/link state: payload and read-request sizing, phantom functions, extended tags, relaxed ordering, no-snoop, auxiliary power, FLR, ASPM, clock power management, common-clock config, retraining, link speed/width, data-link active status, bandwidth management, autonomous bandwidth status/interrupts, and link-speed vector fields.
- PCIe extended state: completion timeout support/value/disable, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, OBFF, 10-bit tag requester/completer support, emergency power reduction, FRS support, TLP prefix support/blocking, SKP ordered-set support, link equalization, crosslink, and deemphasis/compliance settings.
- Interrupt state: MSI/MSI-X capability IDs, chaining pointers, vector counts, enable bits, 64-bit MSI address support, per-vector masking, message address/data, masks, pending bits, MSI-X table and PBA location, function mask, and enable state.
- Error/log state: AER uncorrectable and correctable status bits, error mask bits, severity selection, ECRC generation/check capability and enable bits, multi-header receive/logging flags, first-error pointer, full-width header and TLP-prefix log dwords, and vendor-specific scratch registers.
- ARI/RTR state: ARI next-function and function-group fields plus reset, data-link-up, FLR, and D3hot-to-D0 timing values with RTR validity bits.

## Dependencies and Consumers

This chunk depends only on the C preprocessor and AMD's generated register-header naming convention. It is not directly useful without companion NBIO 4.3.0 register offset/base-index definitions that bind each `BIF_CFG_DEV0_EPF0_VF*_0_*` register name to an address or index.

Expected consumers are AMDGPU NBIO/BIF, PCIe configuration, and SR-IOV-related code paths that compose bitfields, decode config-space state, mask or unmask PCIe errors, configure MSI/MSI-X, or inspect per-VF AER/link/resource state. The generated macro namespace is the API boundary; the header itself does not encode access widths, reset values, valid enumerations, write-one-to-clear behavior, ownership rules, or sequencing constraints.

The repeated VF4/VF5/VF6 layouts imply generated virtual-function instances for device 0 endpoint function 0. Consumers must select the matching VF namespace and matching register address together; the C preprocessor provides no type checking to prevent mixing a VF5 field mask with a VF6 register address.

## Risks and Invariants

- The chunk begins mid-register. VF3 `PCIE_UNCORR_ERR_STATUS` shifts for DLP, surprise-down, poisoned/nonfatal status, and flow-control errors are immediately before line 22339 and are not part of this report's range.
- The chunk ends mid-register. VF7 `STATUS` continues after line 24758 with additional shifts and masks; this chunk does not contain a complete VF7 `STATUS` register or any later VF7 capability blocks.
- Every complete field in this generated header should have a matching `__SHIFT` and `_MASK` macro. Broken pairing would cause downstream read/modify/write helpers or field decoders to compile-fail or silently use stale definitions.
- Some names intentionally contain repeated `MASK`, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register or hardware field name already includes `MASK` and the generator appends the macro-kind suffix.
- Many fields are write-sensitive hardware controls: BARs, bus mastering, memory access, interrupt disable, MSI/MSI-X enable and masks, FLR initiation, link retraining, completion-timeout controls, AER masks/severity, ARI controls, atomic operation controls, and TLP prefix blocking.
- Error status and log fields may have hardware-specific clear, latch, or write-one-to-clear behavior not visible in this mask header. Treating all status bits as ordinary persistent software state would be unsafe.
- Multi-bit fields expose bit positions and widths but not legal encodings or units. Payload size, read-request size, ASPM, link speed/width, completion timeout, OBFF, function group, capability pointers, BAR attributes, and RTR timing values require PCIe/AMD hardware context.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be used with unsigned-aware expressions in consumers to avoid promotion or sign-extension surprises.
- The VF blocks are highly repetitive. Copy/paste or generator drift across VF4/VF5/VF6 would compile cleanly if a caller uses the wrong instance-specific macro family.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of VF3's generated block and the first four `PCIE_UNCORR_ERR_STATUS` shift definitions needed to describe VF3 completely.
- The following chunk continues VF7 `STATUS` and likely the rest of VF7's standard PCI, PCIe, MSI/MSI-X, vendor-specific, AER, ARI, and RTR macro families.
- Companion NBIO 4.3.0 offset/base-index headers are required to attach these field masks and shifts to concrete register addresses.
- Driver source outside this generated header is needed to resolve legal values, register access permissions, SR-IOV virtualization ownership, write-clear semantics, polling/timeout expectations, and sequencing for FLR, link retraining, AER handling, MSI/MSI-X programming, ARI, and RTR timing.
