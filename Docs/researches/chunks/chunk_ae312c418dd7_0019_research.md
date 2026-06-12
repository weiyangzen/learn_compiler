# Chunk Research: chunk_ae312c418dd7_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 43919-46501

## Scope and Role

This chunk is a generated AMD NBIO 7.4 register-field shift/mask header slice. It contains C preprocessor constants only: `#define` macros for field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no functions, types, variables, branches, loops, calls, or executable control paths in this range.

The range starts in the PCIe performance-counter block at `PCIE_PERF_COUNT1_TXCLK`, then covers PCIe performance selectors/counts, HIP address-translation registers, PRBS test/status counters, software reset controls, clock/power management, SMN/RSMU/LNC/SMU interrupt fields, and PCIe power-gating controls. From line 44617 onward it switches to SR-IOV virtual-function register mask blocks for `DEV0_EPF0_VF0` through `DEV0_EPF0_VF7`. The range ends at the `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` comment, before that register's field macros.

## Visible APIs and Register Surfaces

The exported API surface is the macro namespace used by AMDGPU/NBIO register access code. Visible macro families include:

- `PCIE_PERF_*` selectors and counters for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, SLV_NS_C_CLK, and TXCLK2. Control registers select two events and expose upper counter bytes; count registers expose full 32-bit counter data.
- `PCIE_PERF_CNTL_EVENT0_PORT_SEL` and `PCIE_PERF_CNTL_EVENT1_PORT_SEL` choose per-clock-domain performance ports for event 0 and event 1.
- `PCIE_HIP_REG0` through `PCIE_HIP_REG8` describe HIP APT0/APT1 base/limit, enable, PASID mode, request attribute mode, request I/O mode, and mask fields.
- `PCIE_PRBS_*` covers PRBS clear/polarity, lock/error status, bit-count completion, freerun enable, miscellaneous PRBS mode fields, user pattern, low/high bit counts, and per-lane error counters 0-15.
- `SWRST_*` covers global and endpoint software-reset command/status/control fields, including reconfigure and atomic reset, reset completion/wait state, upstream/downstream link reset modes, port config resets, BIF resets, AXI/PCFG/LNC/monitor/halt/CPM/PHY resets, reset-control enables, atomic enables, write-reset enables, and link-training hold bits.
- `CPM_CONTROL`, `PCIE_PGMST_CNTL`, and `PCIE_PGSLV_CNTL` expose PCIe clock gating, L1/L1.1/L1.2 power gating, latency controls, idle indicators, power-gating hysteresis, firmware exit control, and slave idle hysteresis fields.
- `SMN_APERTURE_ID_A/B`, `RSMU_*`, `RSMU_BIOS_TIMER_*`, `LNCNT_*`, `LNC_*_WACC_REGISTER`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, and `SMU_PCIE_DF_Address` describe SMN aperture IDs, RSMU master/slave behavior, RSMU power gating, BIOS timer programming, LNC counters/weights/accumulators, SMU interrupt status sharing, and a RAS interrupt-control address field.
- `BIF_BX_DEV0_EPF0_VF[0-7]_*` and `RCC_DEV0_EPF0_VF[0-7]_*` define repeated SR-IOV VF register field layouts for MM index/data windows, RCC error/status/configuration, doorbell apertures, BME and atomic error status, HDP coherency flush, GPU HDP flush request/done bits, transaction-pending status, LUT bypass, mailbox buffers/control/interrupts, VM/HV mailbox state, and MSI-X table/PBA fields.

## Control Flow

There is no local software control flow. Runtime behavior is indirect: driver code includes this generated header and uses the macros together with companion register-address macros to compose, mask, update, or decode 32-bit MMIO/SMN register values.

The implied hardware flows are outside this chunk:

- Performance monitoring code selects PCIe event sources and reads counter registers.
- PCIe link/reset-management code programs `SWRST_*` command/control bits and polls `RESET_COMPLETE`, `WAIT_STATE`, or link-reset status bits.
- Clock and power management code enables/disables gating and checks idle status via `CPM_CONTROL`, `PCIE_PGMST_CNTL`, and `PCIE_PGSLV_CNTL`.
- PRBS diagnostics configure test modes, clear counters, poll lock/completion status, and read per-lane error counters.
- SR-IOV PF/VF management code configures per-VF MM apertures, doorbell aperture access, memory size/reserved configuration, IOV function identity, mailbox handshakes, HDP flushes, and MSI-X vectors.

## State and Data Model

All state represented here is hardware register state. The chunk itself has no mutable software state and performs no initialization.

Each `__SHIFT` macro gives the least-significant bit for a field, and each `_MASK` macro gives the occupied bit range in a 32-bit register word. Common field shapes in this chunk are single-bit enables/status flags, multi-bit selectors, full 32-bit data/payload/counter fields, 64-bit values split into high and low registers, clear/status pairs, and per-engine bitmaps.

Important visible state groups are:

- PCIe performance counter state: event 0/1 selection, per-domain port selection, 32-bit counter values, and upper counter fields for several clock domains.
- HIP/APT address state: APT0/APT1 base and limit high/low portions, enable bits, PASID mode, request attribute mode, request I/O mode, and HIP mask bits.
- PRBS diagnostic state: enable/test-mode/data-rate/check-error-mask fields, clear/polarity/freerun controls, lock/error/bit-count status, user pattern, bit-count limits, and 16 error-count registers.
- Reset state: command bits, reset status bits, control-enable bits, atomic-enable bits, write-enable bits, endpoint reset modes, and training-hold bits across ports, BIF, AXI, PCFG, LNC, monitor, halt, CPM, and PHY domains.
- Power and clock state: dynamic clock gates, low-power state gates, latency encodings, idle observations, power-gating enables, hysteresis, and firmware exit behavior.
- RSMU/SMU/LNC state: aperture identifiers, invalid-read/write handling, MAC/PHY power gating, BIOS timer period/clock rate, LNC window/counter/weight/accumulator data, interrupt sharing fields, and RAS interrupt-control address selection.
- Per-VF SR-IOV state: MM index/data aperture fields; invalid SR-IOV register access and doorbell-read status; doorbell aperture enable/base/size/mode; config memory size/reserved data; function identity and IOV enable; BME-low DMA status and clear; unsupported atomic operation status and clear; HDP flush address/request/done bits for CP0-CP9 and SDMA0-SDMA1; BIF master/slave transaction-pending bits; LUT bypass; transmit/receive mailbox payload/control/interrupt fields; compact VM/HV mailbox data/valid/ack/interrupt bits; MSI-X vector address/data/control and pending bits.

## Dependencies

This chunk has no direct compile-time dependency beyond the C preprocessor, but it is meaningful only inside the generated AMD register-header contract:

- Companion NBIO 7.4 address headers provide register offsets for the register names whose bit fields are described here.
- AMDGPU/NBIO code depends on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings when using generated register access helpers.
- The numeric values depend on AMD's ASIC register database. This `_sh_mask` file does not encode reset values, access permissions, enumerated values, side effects, or required programming sequences.
- The repeated VF blocks depend conceptually on SR-IOV virtualization, PF/VF register decoding, mailbox protocol, doorbell routing, HDP flush semantics, and MSI-X table/PBA behavior.
- The reset and power fields depend on PCIe link state, clock-domain state, firmware/SMU coordination, and hardware readiness rules that are not present in this macro-only slice.

## Risks and Invariants

- These macros are hardware ABI metadata. An incorrect shift or mask can write the wrong bit, miss a status bit, clear an unrelated latched field, or corrupt another register field during read-modify-write.
- `__SHIFT` and `_MASK` pairs must stay aligned. A single-bit field at shift `0x10` must have a matching `0x00010000L`-style mask; multi-bit fields must preserve exact width.
- Macro names are API. Renaming or deleting generated names can break consumers even if the numeric values are unchanged.
- Many visible fields look like status/clear pairs, such as BME-low and unsupported atomic error fields. External code must know which bits are read-only, write-one-to-clear, sticky, or edge-sensitive.
- Reset fields are high risk: misprogramming `SWRST_*` can reset BIF, PHY, endpoint, AXI, PCFG, LNC, CPM, or link-training state while the device is active.
- Power/clock gating fields must be sequenced with idle/status checks and firmware coordination. This chunk exposes masks for gates and idle indicators but not the legal transitions.
- PRBS fields are diagnostic/test controls; enabling test modes or changing data rate/check masks on a live link can disrupt normal PCIe traffic.
- SR-IOV per-VF register blocks are highly repetitive. The VF0-VF7 layouts are expected to remain parallel except where the chunk boundary truncates VF7; apparent differences should be verified against adjacent chunks and generated source data before being treated as intentional.
- Doorbell, mailbox, HDP flush, and MSI-X fields affect guest/host communication and interrupt delivery. Incorrect aperture, enable, ack/valid, mask, or pending-bit handling can break VF isolation or lose interrupts.

## Unresolved Cross-Chunk References

- The `PCIE_PERF_COUNT1_TXCLK` register begins at the first visible line of this chunk. Its paired `PCIE_PERF_CNTL_TXCLK` and `PCIE_PERF_COUNT0_TXCLK` definitions are in the previous chunk.
- The `PCIE_PRBS_MISC` block depends on PRBS field meanings and test-mode encodings not present in this `_sh_mask` slice.
- The reset, power-gating, RSMU, SMU, and LNC fields need companion address headers, reset/access metadata, and call sites to determine legal sequencing and side effects.
- The SR-IOV VF repetition visible here starts at VF0 but likely continues after VF7 in later chunks. This chunk ends in the middle of VF7's `BIFDEC2` MSI-X area: vector 0 fields and vector 1 address fields are visible, but `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` field macros, vector 1 control, vector 2 fields, and PBA fields are outside the requested range.
- Register offsets, reset values, enumerated field values, access permissions, and hardware programming order are not present in this `_sh_mask` header and must be resolved from companion generated headers, AMDGPU NBIO/SRIOV call sites, or hardware documentation.
