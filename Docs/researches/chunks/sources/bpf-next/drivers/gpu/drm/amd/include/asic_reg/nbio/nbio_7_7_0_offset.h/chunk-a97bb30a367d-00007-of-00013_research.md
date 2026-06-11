## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

Partial view of a generated-style AMD NBIO 7.7.0 register offset header. This chunk is entirely C preprocessor constants: register address macros and matching `_BASE_IDX` macros, with no functions, types, includes, or executable logic visible.

Purpose: expose hardware register offsets for AMD GPU NBIO/PCIe blocks. Consumers can reference symbolic names such as `regBIFP4_0_PCIE_LC_CNTL` instead of hard-coded numeric offsets. The values are hardware-interface constants and should be treated as ABI-like data for register access and diagnostic tooling.

Important visible blocks:
- `nbio_pcie0_bifp4_pciedir_p`, base address comment `0x11144000`, with `regBIFP4_0_*` PCIe port/link-control, RX/TX credit, error-injection, strap, L1 PM substate, and flow-control registers.
- Tail of a preceding `regBIFP3_0_*` block, covering similar PCIe port/link-control and TX/RX registers around `0x410c50` to `0x410dad`.
- `nbio_pcie0_pciedir`, base address comment `0x11180000`, with `regBIF0_*` PCIe controller, debug, AER mask, link state/status, I2C, perf counters, PRBS diagnostics, software reset, CPM, SMU interrupt handshake, RX margining, TX tracking, master control/status, and fenced registers.
- `nbio_pcie1_bifplr0_cfgdecp` through partial `nbio_pcie1_bifplr3_cfgdecp`, base comments from `0x11200000` upward, defining PCIe configuration-space-like registers for root ports/layers: vendor/device IDs, command/status, bridge windows, PM/PCIe/MSI capabilities, AER, VC, ACS, multicast, L1 PM substates, DPC, ESM, data-link feature, 16GT/32GT link capability/status, margining, CCIX, and lane equalization registers.

Important symbols/configuration:
- Every visible register has a paired `*_BASE_IDX` macro, consistently set to `5`.
- Register names encode block, instance, and semantic role: e.g. `BIFPLR2_1` appears to identify a PCIe1 BIFPLR port instance, while suffixes like `LINK_STATUS_32GT` or `LANE_15_MARGINING_LANE_STATUS` identify PCIe feature areas.
- Several macro pairs intentionally share the same numeric offset because they refer to fields within the same register DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `LINK_CNTL`/`LINK_STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and many lane-control/status aliases.

Dependencies and integration role:
- The only visible dependency is the C preprocessor. This header is meant to be included by lower-level AMDGPU/NBIO code or tooling that performs indexed register reads/writes.
- It provides offsets only, not bit masks or shift definitions. Field extraction likely requires companion headers not visible in this chunk.
- The comments’ address blocks and base addresses are documentation anchors; the actual macros expose encoded offsets such as `0x420010` rather than the full commented base address.

Risks:
- Manual edits are high risk: one wrong offset or `_BASE_IDX` value can target the wrong hardware register.
- Duplicate offsets are not necessarily bugs; they often represent different named fields in one register. Deduplicating them would lose semantic names.
- Error-injection, reset, power-management, and link-training registers are present; accidental writes by consumers could destabilize PCIe links or device state.
- This chunk starts and ends mid-file, so include guards, generation comments, neighboring blocks, and complete `regBIFPLR3_1_*` coverage are not visible.

Study notes:
- Read the file as a register map, not as hand-written logic.
- Track patterns by address block: `BIFP*_0` covers PCIe port/link registers, `BIF0` covers broader PCIe controller registers, and `BIFPLR*_1` mirrors PCIe config/capability space for multiple PCIe1 logical ports.
- When debugging consumers, verify both the symbolic register macro and its `_BASE_IDX`; both are part of the access contract.
