# Chunk Research: chunk_d2502952a4d9_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, lines 17039-19469.

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register offset header segment. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, structs, enums, executable statements, local variables, or include directives in this range.

The chunk exports 2,387 `#define`s: 1,193 register-address macros plus 1,194 matching `*_BASE_IDX` macros. Nearly all `*_BASE_IDX` values in this range are `5`, indicating the same register-base index for these NBIO/PCIe register apertures.

## APIs And Macro Surface

The public API is a set of register-offset macros following the local AMD convention:

- `reg<REGISTER_NAME>`: an encoded register offset/address value, such as `regBIFPLR6_0_VENDOR_ID` or `regPCIE_CNTL`.
- `reg<REGISTER_NAME>_BASE_IDX`: the register aperture/base index used by AMDGPU register access helpers.

Visible address blocks in this chunk:

- Lines 17039-17140: tail of `nbio_pcie0_bifplr5_cfgdecp`, continuing from the previous chunk. It covers PCIe lane margining for lanes 11-15, CCIX capability/control registers, ESM equalization control at 20GT and 25GT, and CCIX translation capability/control.
- Lines 17142-17688: complete `nbio_pcie0_bifplr6_cfgdecp`, base address `0x11106000`. This is a PCIe bridge/root-port configuration register set with standard PCI configuration IDs/classes, bridge windows, MSI/MSI-X and power management capability registers, PCIe capability/device/link/slot/root controls, AER, ACS/ARI/SRIOV-like capability records, lane margining, CCIX, and ESM equalization controls.
- Lines 17690-19088: seven repeated per-port PCIe directory blocks, `nbio_pcie0_bifp0_pciedir_p` through `nbio_pcie0_bifp6_pciedir_p`, with base addresses `0x11140000` through `0x11146000`. Each block exports the same register layout under `regBIFP0_...` through `regBIFP6_...`.
- Lines 19090-19366: `nbio_pcie0_pciedir`, base address `0x11180000`, exporting global PCIe directory/control, link-controller, flow-control, performance counter, strap, PRBS, software reset, CPM, SMN aperture, lane-count, power-gating, RX margin, and presence-detect registers.
- Lines 19368-19372: `nbio_iohub_nb_fastreg_fastreg_cfgdec`, base address `0x13b07000`, containing `regFASTREG_APERTURE`.
- Lines 19374-19469: beginning of `nbio_iohub_nb_misc_misc_cfgdec`, base address `0x13b10000`, covering NBIO LCLK deep-sleep masking, software interrupt controls, CAM target registers, DMA dropped logs, VDM controls, XBAR stall controls, FASTREG base-address registers, scratch registers, and the first trap status/request register.

The repeated `BIFP0`-`BIFP6` per-port register layout includes these major groups:

- `PCIEP_*`: reserved/scratch/port control, private error injection, NAK and LTR capture, straps, BCH ECC, HPGI, descriptor, and performance-control registers.
- `PCIE_TX_*`: transmit control, requester ID, sequence/replay, ACK latency, DLLP, credits advertised/initialized/status, CCIX port controls, and attribute controls.
- `PCIE_RX_*`: receive control, expected sequence, vendor-specific controls, allocated credits, and CCIX receive control in the global block.
- `PCIE_FC_*`: posted, non-posted, and completion flow-control registers for default VC and VC1.
- `PCIE_AER_*`: private uncorrectable mask and trigger registers in per-port blocks plus common AER mask in the global block.
- `PCIE_LC_*` and `PCIE_LINK_*`: link-controller training, link width/speed, state/status, equalization coefficients, bandwidth changes, L1 PM substates, port ordering, fine-grain clock gating, and save/restore registers.

## Control Flow

There is no direct software control flow in this chunk. The control effect is indirect: AMDGPU code includes this header and passes these constants to register read/write or indexed-register helper macros.

Hardware sequencing implied by the register names includes:

- PCIe bridge discovery/configuration through `BIFPLR6_0_*` config-space register offsets, including capability-list traversal and device/link/slot/root controls.
- Per-port transmit and receive setup through `BIFP[0-6]_PCIE_TX_*`, `PCIE_RX_*`, credit accounting, replay/NAK counters, and DLLP controls.
- Link training and power-management flows through `BIFP[0-6]_PCIE_LC_*`, `PCIE_LINK_MANAGEMENT_*`, and `PCIE_LC_L1_PM_SUBSTATE*`.
- Error and diagnostics paths through AER private masks/triggers, PRBS bit/error counters, last-TLP capture registers, trap request/status registers, dropped-DMA logs, and scratch registers.
- Reset and power/clock behavior through `SWRST_*`, `CPM_*`, `LC_CPM_CONTROL_*`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and `NBIO_LCLK_DS_MASK`.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state. Important state categories include:

- PCIe configuration state: vendor/device IDs, command/status, class/revision, bridge window registers, interrupt line/pin, ROM base, capability pointers, and extended capability records in `BIFPLR6_0`.
- PCIe capability and link state: device/link/slot/root controls and status, L1 PM substates, link width and speed controls, link-management status/masks, equalization coefficient controls, and save/restore state.
- Transaction-layer and data-link state: TX requester/sequence/replay/ACK latency controls, RX expected sequence, flow-control credits, NAK counters, last received/transmitted TLP snapshots, and FCU thresholds.
- CCIX and ESM state: CCIX capability/control/status/translation offsets, per-port CCIX registers, and 20GT/25GT ESM lane equalization controls. Several lane macros intentionally alias four lanes to one register offset, reflecting packed per-lane fields within a single register.
- Diagnostics and validation state: PRBS controls/status/user pattern/bit counts/error counts, performance counters across TXCLK and SCLK domains, AER private trigger/mask registers, and trap request/status registers.
- NBIO fabric/misc state: CAM target address/data/mask registers, DMA dropped-log registers for posted and non-posted traffic, VDM controls, XBAR port stall controls, FASTREG aperture/base registers, software NMI/SMI/SCI/GIC/SYNCFLOOD controls, and scratch registers.

## Dependencies

This range depends on the surrounding generated header and AMDGPU register-access infrastructure for useful interpretation:

- The header guard, copyright, and earlier NBIO address blocks are outside this chunk.
- Bitfield masks and shifts for these offsets are not defined here; companion `*_sh_mask.h` headers provide field-level encoding constants.
- Register access helpers in AMDGPU driver code decide how `reg...` and `reg..._BASE_IDX` are translated to MMIO, SMN, or indexed-register accesses. This chunk only supplies numeric constants.
- The per-port blocks rely on naming regularity across `BIFP0` through `BIFP6`; code that chooses a port dynamically must map the selected port to the matching macro family or computed offset.
- Some macro names are shared across ASIC-version headers such as other `nbio_*_offset.h` files. Including the wrong ASIC-generation header would provide plausible but potentially incorrect offsets or base indices.

## Risks And Edge Cases

- Manual edits are high risk because this file is generated-style register data. A one-digit offset typo or wrong `BASE_IDX` can silently redirect hardware register accesses.
- Multiple macro names intentionally map to the same address. Examples include packed PCI config dwords such as vendor/device ID pairs, command/status pairs, and lane equalization groups where several lanes share one register offset. Consumers must use the matching bit masks from other headers to avoid overwriting neighboring fields.
- The chunk starts and ends on address-block boundaries poorly suited to independent semantic analysis. It starts with a lone `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS_BASE_IDX` before the matching address macro in the previous chunk, and it ends after `regTRAP_REQUEST0_BASE_IDX` while the trap request/data/response register family continues afterward.
- Per-port `BIFP0`-`BIFP6` blocks are highly repetitive. Any generated mismatch among port suffix, address stride, or register name would be subtle and likely not caught by C compilation.
- All register offsets are plain preprocessor integer constants. Call sites must use the correct access width, base index, and ASIC-specific access path; the macros do not encode permissions, volatility, reset behavior, or field widths.
- Diagnostic and control registers such as PRBS, software reset, stall controls, AER triggers, trap requests, and CAM target programming may have side effects when written. This header does not distinguish read-only, write-one-to-clear, trigger, or destructive registers.

## Unresolved Cross-Chunk References

- Lines before 17039 complete the `BIFPLR5_0` lane-margining sequence for lanes 0-11 and define the missing `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS` address macro. This chunk only begins at its `BASE_IDX`.
- The `nbio_pcie0_bifplr5_cfgdecp` address-block comment and base address are outside the chunk; only its tail is visible here.
- Lines after 19469 continue the `nbio_iohub_nb_misc_misc_cfgdec` trap register family with `TRAP_REQUEST1` through later request-data and response registers. This chunk only includes `TRAP_STATUS` and `TRAP_REQUEST0`.
- Field-level semantics for all offsets, including exact bit meanings for `PCIE_LC_*`, `SWRST_*`, `CPM_*`, `CAM_*`, `STALL_CONTROL_*`, and `TRAP_*`, must be resolved from companion mask/shift headers or hardware documentation.
- Higher-level call paths that program these registers are not visible in this header chunk, so ordering constraints such as reset sequencing, link retraining, PRBS enable/clear order, or CAM programming order remain cross-file concerns.
