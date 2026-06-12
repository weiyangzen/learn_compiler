# Chunk Research: chunk_48b2d3810097_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` lines 34221-36651.

## Scope

This chunk is a generated AMD NBIO 2.3 register bitfield header slice. It contains preprocessor definitions only: 2,149 `#define` entries, split into 1,075 `__SHIFT` macros and 1,074 `*_MASK` macros. There are no C functions, structs, storage objects, or runtime branches in the range.

The visible address block is `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`, describing PCI configuration-space and PCIe extended-capability bitfields for device 0, endpoint function 0 virtual functions. The chunk starts inside `VF8_COMMAND`, covers the rest of VF8, all of VF9 and VF10, and ends inside `VF11_LINK_CNTL2`.

## API Surface

The API exposed by this chunk is a flat macro namespace consumed by C code that includes `nbio_2_3_sh_mask.h`:

- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit position for packing or extracting a field.
- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK` gives the field mask.

Virtual-function coverage in this line range:

- `VF8`: tail of `COMMAND` plus `STATUS` through `PCIE_ARI_CNTL`.
- `VF9`: complete register mask/shift sequence from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF10`: complete register mask/shift sequence from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF11`: `VENDOR_ID` through the `__SHIFT` entries for `LINK_CNTL2`; matching `LINK_CNTL2` masks begin just after this chunk.

Major register families repeated for the covered virtual functions:

- Conventional PCI config header: vendor/device ID, command/status, revision and class code bytes, cache line, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem/vendor adapter ID, ROM BAR, capability pointer, legacy interrupt line/pin, and min/max latency.
- PCIe capability: capability list header, PCIe capability flags, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X: MSI capability list/control, message address/data/mask/pending fields for 32-bit and 64-bit layouts, MSI-X capability list/control, table offset/BIR, and PBA offset/BIR.
- Vendor-specific PCIe extended capability: enhanced capability list fields, vendor-specific header fields, and two vendor-specific payload registers.
- Advanced Error Reporting: AER enhanced capability list, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control fields, header log dwords, and TLP prefix log dwords.
- ATS and ARI extended capabilities: ATS enhanced capability list/capability/control and ARI enhanced capability list/capability/control fields.

## Control Flow

There is no executable control flow in the chunk. All behavior occurs in downstream driver code after preprocessing. Expected use patterns are:

- Compose a field value for a config-space write with `(value << SHIFT) & MASK`.
- Extract a field from a read register value with `(reg & MASK) >> SHIFT`.
- Test single-bit status or capability fields directly using the mask.
- Use status, mask, and severity fields to classify PCIe/AER conditions or to suppress selected reporting paths.

The repeated VF8-VF11 pattern implies downstream code can select an offset from `nbio_2_3_offset.h` and pair it with the corresponding shift/mask macro from this header for a specific virtual function. This chunk itself does not select the VF, perform reads/writes, or enforce any ordering.

## State Represented

The macros describe hardware-visible PCIe configuration state rather than C state:

- Endpoint identity and layout: vendor ID, device ID, revision, class/subclass/programming interface, header type, BARs, ROM BAR, subsystem IDs, and capability pointer.
- Command and status state: I/O and memory access enable, bus mastering, SERR, interrupt disable, immediate readiness, interrupt status, capability list presence, target/master abort indicators, system error, and parity error status.
- PCIe advertised capabilities: maximum payload support, phantom functions, extended tags, L0s/L1 latency, role-based error reporting, slot power fields, FLR capability, supported link speeds, link width, ASPM-related capabilities, OBFF, LTR, atomics, ten-bit tags, FRS, crosslink support, DRS-related fields, and 8 GT/s equalization status.
- PCIe controls: error reporting enables, relaxed ordering, max payload/read request size, extended tag, no-snoop, FLR initiation, completion timeout policy, ARI forwarding, atomic op request/egress controls, IDO, LTR, emergency power reduction request, OBFF, end-to-end TLP prefix blocking, link disable/retrain/common-clock/interrupt controls, and target link speed/compliance controls.
- Interrupt message state: MSI enable, multiple-message capability/enable, 64-bit MSI support, per-vector masking, MSI address/data/mask/pending registers, MSI-X table and PBA metadata.
- AER state: data link, surprise-down, poison, flow-control, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, uncorrectable internal, MC blocked, atomic egress blocked, TLP prefix blocked, correctable receiver/bad TLP/DLLP/replay/timer/advisory/internal/header-log-overflow errors, header log contents, and TLP prefix log contents.
- ATS/ARI state: capability IDs/versions/next pointers, invalidation queue depth, STU, ATC enable, ARI function group capability/enablement, and next-function number.

## Dependencies

This header slice is only one part of the generated register interface:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the matching `cfgBIF_CFG_DEV0_EPF0_VF8_0_*`, `VF9_0_*`, `VF10_0_*`, and `VF11_0_*` config offsets.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h` supplies reset/default values for these same VF config registers.
- The file-level include guard and copyright/header context are outside this chunk near the top of `nbio_2_3_sh_mask.h`.
- Direct include users in the AMDGPU tree include `amdgpu/nbio_v2_3.c`, `amdgpu/mxgpu_nv.c`, and SMU11 power-management files such as `navi10_ppt.c` and `sienna_cichlid_ppt.c`. Exact runtime use of these VF8-VF11 constants was not visible in this chunk.
- Hardware semantics, access permissions, write-one-to-clear behavior, reset side effects, and PCIe capability-chain rules are not encoded in the macros and must come from AMD NBIO/PCIe documentation or companion generated metadata.

## Risks

- Chunk boundary risk: the range begins after the first `VF8_COMMAND` shift definitions and ends before the `VF11_LINK_CNTL2` mask definitions, so neither boundary register is complete in this report.
- Generated macro names are global C preprocessor symbols. Any duplicate or stale generated name can silently affect driver compilation or field selection.
- Shift/mask constants are untyped integer literals using the `L` suffix. Consumers must avoid accidental sign/width assumptions when combining them with 32-bit register values.
- The repeated VF blocks are highly regular. A single copied bit-position error would be hard to notice in review but could affect only one virtual function, causing asymmetric SR-IOV behavior.
- Several fields control or report disruptive hardware state, including bus mastering, memory access, FLR initiation, link disable/retrain, completion timeout, AER masks/severity, MSI/MSI-X masking, ATS ATC enable, and ARI forwarding. Misuse can lead to lost interrupts, bad PCIe capability advertisement, failed VF reset, incorrect error handling, or broken DMA reachability.
- The header documents field layout only. It does not say whether status bits are sticky, read-clear, write-one-to-clear, reserved-on-write, or hardware-owned.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `addressBlock` comment for `VF8` and the beginning of `BIF_CFG_DEV0_EPF0_VF8_COMMAND`, including `IO_ACCESS_EN` through `MEM_WRITE_INVALIDATE_EN` shift definitions.
- Next chunk: contains the remaining `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` mask definitions, `VF11_LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, ARI fields, and likely following virtual-function blocks.
- Earlier/later chunks of the same file are needed to see whether VF0-VF7 and VF12+ follow the same generated layout and to identify any exceptions in the virtual-function sequence.
- Companion offset/default headers must be correlated before using these constants in code changes, because this chunk provides bit layout but not register addresses or reset values.
