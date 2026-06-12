# Chunk Research: chunk_7b7e5562cce5_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 51473-54219

## Scope

This chunk is part of the generated AMD NBIO 2.3 ASIC register shift/mask header. It contains C preprocessor constants only: no functions, types, storage, or executable statements. The exported surface is a large set of `#define` macros whose names encode a hardware register, field name, and whether the value is the field shift or mask.

The line window starts in the middle of an MSI-X vector-table register at `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA_MASK`, then covers the remainder of MSI-X vector entries 104-255, the MSI-X pending-bit-array registers, and a broad `nbio_pcie0_pswusp0_pciedir_p` PCIe port/register block. It ends at the first shift field of `PCIE_LC_BEST_EQ_SETTINGS`, so that final register is incomplete in this chunk.

Within the requested range there are 2,068 `#define` lines: 1,034 `__SHIFT` constants and 1,034 `_MASK` constants across 674 register symbols. The equal counts are incidental because the chunk starts with one orphan mask and ends with one orphan shift.

## APIs And Register Macro Surface

The public API is compile-time availability of register field constants. Consumers combine these constants with companion register-offset macros and AMDGPU register access helpers to build, read, or update 32-bit hardware register values. The dominant macro pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro families visible in this chunk:

- MSI-X table entries `PCIEMSIX_VECT104` through `PCIEMSIX_VECT255`. Each full vector entry exposes `ADDR_LO.MSG_ADDR_LO`, `ADDR_HI.MSG_ADDR_HI`, `MSG_DATA.MSG_DATA`, and `CONTROL.MASK_BIT` fields. `ADDR_LO` masks preserve DWORD alignment by starting at bit 2, address-high and message-data fields are full 32-bit fields, and control exposes a single mask bit. The chunk begins after the shift for `PCIEMSIX_VECT104_MSG_DATA`.
- MSI-X pending-bit-array registers `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a full-width `PENDING_BITS` field. These represent interrupt pending state for the MSI-X table.
- PCIe port baseline registers `PCIEP_RESERVED`, `PCIEP_SCRATCH`, and `PCIEP_PORT_CNTL`. `PCIEP_PORT_CNTL` includes slave request enable, snoop override, hotplug/PME/power-fault enables, bus-mastering PMI behavior, completion payload sizing, poisoned unsupported-request mode, and max completion payload mode fields.
- PCIe transmit path registers: `PCIE_TX_CNTL`, `PCIE_TX_REQUESTER_ID`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_CNTL_2`, advertised and initial credit registers for posted/non-posted/completion traffic, credit status, and FCU thresholds.
- PCIe flow-control and lane-status registers: `PCIE_P_PORT_LANE_STATUS`, `PCIE_FC_P`, `PCIE_FC_NP`, `PCIE_FC_CPL`, and VC1-specific flow-control credit registers.
- Error, RX, and virtualization controls: `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, RX allocated-credit registers, physical-layer and transaction-layer error injection registers, `PCIEP_SRIOV_PRIV_CTRL`, and `PCIEP_NAK_COUNTER`.
- PCIe link-control and link-training registers: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PSWUSP0_PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LINK_MANAGEMENT_CNTL2`, `PSWUSP0_PCIE_LC_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_CDR_CNTL`, `PCIE_LC_LANE_CNTL`, `PCIE_LC_CNTL3`, `PCIE_LC_CNTL4`, `PCIE_LC_CNTL5`, `PCIE_LC_FORCE_COEFF`, and the start of `PCIE_LC_BEST_EQ_SETTINGS`.

There are no callable C APIs in this chunk. The API contract is that these generated numeric constants match NBIO 2.3 hardware bitfield layout.

## Control Flow

There is no runtime control flow in the chunk. Source order follows hardware register grouping:

1. Continuation of the MSI-X vector table, from the tail of vector 104 through vector 255.
2. MSI-X pending-bit-array registers 0-7.
3. Start of the `nbio_pcie0_pswusp0_pciedir_p` address block.
4. PCIe port, TX sequencing, requester ID, replay, acknowledgement, NOP DLLP, and credit advertisement/initialization/status fields.
5. Flow-control, lane-status, error-control, RX-control, allocated-credit, error-injection, SR-IOV, and NAK-counter fields.
6. Link control, link training, link width, FTS, speed change, LTSSM state, link management, bandwidth-change interrupt/status, CDR, lane corruption, equalization, and forced-coefficient fields.
7. The first `PCIE_LC_BEST_EQ_SETTINGS__LC_BEST_PRESET__SHIFT` define, with the rest of that register outside this chunk.

At runtime, control flow is supplied by code that includes this header and performs register reads/writes. For example, AMDGPU NBIO code uses fields such as `PCIE_LC_CNTL3__LC_DSC_DONT_ENTER_L23_AFTER_PME_ACK_MASK`, while power-management code reads `PSWUSP0_PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK` and shifts it by the corresponding `__SHIFT`. This header only supplies bit positions and masks.

## State Model

The chunk describes hardware register state but owns no software state.

Important hardware state represented here includes:

- MSI-X delivery state: per-vector message address, message data, vector masking, and PBA pending bits.
- PCIe port policy state: slave request enablement, hotplug/PME/power-fault handling, completion payload limits, snoop behavior, and poisoned/unsupported-request handling.
- TX path state: packet packing/flush behavior, request ordering controls, requester ID, vendor-specific DLLP/message fields, outstanding non-posted request limits, transmit and acknowledged sequence numbers, replay count/timer, acknowledgement latency limit, NOP DLLP send/data fields, skid credit limit, and advertised/initial credits for posted, non-posted, and completion traffic.
- Flow-control state: advertised or allocated posted/non-posted/completion data/header credits, VC1 credit variants, current credit-status bits, and FCU thresholds.
- Error and diagnostic state: AER/error-reporting controls, synthetic LCRC/ECRC generation, header-log timers/status, buffer halt status/reset, physical-layer error injection modes, transaction-layer error injection modes, RX/TX NAK counters, and corrupted-lane bitmaps.
- RX path state: ignore masks for IO, byte-enable, message, CRC, config, completion, poisoned, length, payload, traffic-class, unsupported-request, address-translation, PASID/prefix, and timeout conditions; NAK generation; completion timeout behavior; TPH disable; and allocated receive credits.
- SR-IOV state: VF mapping mode and VF preservation behavior when `VFENABLE` is cleared.
- Link and training state: LTSSM training controls, power state, ASPM/L0s/L1/L23 behavior, link reset and recovery triggers, lane width read/target/reconfiguration controls, dynamic lane power behavior, FTS/EIE settings, link speed override/current/target state, speed-change attempts and completion status, bandwidth-change interrupt/status bits, CDR test settings, equalization/de-emphasis settings, local/forced coefficients, and best-equalization reporting started at the chunk boundary.

The constants use `L`-suffixed integer literals. Most fields are subfields of 32-bit hardware registers; some masks are full-width `0xFFFFFFFFL`, and several high-bit fields use masks such as `0x80000000L` or `0xE0000000L`.

## Dependencies And Integration

This header is guarded by `_nbio_2_3_SH_MASK_HEADER` and is generated for NBIO 2.3. It depends on companion generated register-offset headers for actual register addresses and base indices; this file only defines field layout. For this chunk, relevant companion symbols include offsets for `PCIEMSIX_VECT*`, `PCIEMSIX_PBA_*`, `PCIEP_*`, `PCIE_TX_*`, `PCIE_RX_*`, and `PCIE_LC_*` registers.

The macros are integrated through AMDGPU and power-management code that includes NBIO/BIF register headers and uses register helpers to perform masked reads and writes. Visible cross-file consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, which uses `PCIE_LC_CNTL3__LC_DSC_DONT_ENTER_L23_AFTER_PME_ACK_MASK`.
- Other NBIO generation files such as `nbio_v4_3.c`, `nbio_v6_1.c`, `nbio_v6_3_1.c`, and `nbio_v7_4.c`, which use similarly named link-control fields for adjacent ASIC generations.
- PowerPlay hardware managers such as `vega10_hwmgr.c`, `vega12_hwmgr.c`, and `vega20_hwmgr.c`, which read `PSWUSP0_PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK` with its shift to determine current PCIe data rate.
- Older BIF headers such as `bif_4_1_sh_mask.h` and `bif_5_0_sh_mask.h`, which carry related `PCIE_LC_CNTL3` field names for older hardware blocks. Similar names do not guarantee identical field semantics across generations.

The MSI-X vector macros also depend on PCI/MSI-X setup code and the corresponding offset macros to map each vector table entry to its register address. This chunk alone cannot identify BAR mapping, access method, reset values, or access permissions.

## Risks

- A wrong shift or mask silently corrupts hardware programming because downstream register helper code trusts these generated constants.
- The MSI-X vector region is highly repetitive. A generator or copy error in one vector number, address-low alignment mask, message-data field, or mask bit could break only a subset of interrupts and be hard to diagnose.
- The chunk starts and ends mid-register. Local validation cannot prove `PCIEMSIX_VECT104_MSG_DATA` or `PCIE_LC_BEST_EQ_SETTINGS` are complete or paired correctly without adjacent chunks.
- Many fields are status, clear, trigger, or side-effect controls, but this shift/mask header does not encode access type. Examples include link reset/recovery, speed-change initiation, bandwidth-change status, error injection, NAK generation, buffer halt reset, and equalization controls.
- Error injection fields are dangerous if accidentally enabled in production paths. The header cannot distinguish diagnostic-only fields from normal control fields.
- Link-control fields influence PCIe training, ASPM, L0s/L1/L23 entry/exit, lane width, speed, and equalization. Incorrect use can cause link retraining failures, bandwidth loss, power-management regressions, or device disappearance.
- Some field names are shared with older BIF/NBIO headers while bit layouts may differ by ASIC generation. Consumers must include the header matching the active hardware generation.
- Full-width masks and high-bit `L` constants rely on compiler treatment of long integer literals and downstream casts. Existing kernel code normally handles these as unsigned register values, but ad hoc arithmetic could sign-extend or compare unexpectedly on unusual paths.

## Unresolved Cross-Chunk References

- The `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA__SHIFT` define is immediately before this line range. This chunk only contains the corresponding mask.
- MSI-X vector entries before 104, including the start of the vector table and its address-block context, are in earlier chunks.
- Register offsets and base indices for all symbols in this range are outside this `*_sh_mask.h` file, in companion generated offset headers.
- `PCIE_LC_BEST_EQ_SETTINGS` continues after line 54219 with the remaining best preset/precursor/cursor/postcursor/FOM/settings-rate fields and masks.
- Later PCIe LC registers after `PCIE_LC_BEST_EQ_SETTINGS`, including any additional forced equalization request or newer training controls, are outside this chunk.
- Access permissions, reset defaults, write-one-to-clear behavior, polling requirements, and required sequencing are not represented in this header and must come from the hardware register source or higher-level AMDGPU code.
