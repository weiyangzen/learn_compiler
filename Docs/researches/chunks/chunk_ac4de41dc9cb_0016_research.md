# Chunk Research: chunk_ac4de41dc9cb_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 36792-39259

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register/address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct MMIO/SMN/PCI accesses in this range.

The visible API surface is the macro namespace used by AMDGPU NBIO, SR-IOV, MXGPU, and Vega power-management code together with matching `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h` headers. Direct include sites visible in this repository include `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, `pm/powerplay/hwmgr/vega12_inc.h`, `amdgpu/psp_v3_1.c` for offsets, and `display/dc/resource/dce120/dce120_resource.c` for offsets.

This range contains 2,148 `#define` lines and 312 comment lines. It starts in the middle of `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2`, after several `*_SHIFT` and early capability mask definitions, and ends at the comment for `PCIE_PERF_COUNT1_SLV_NS_C_CLK` before that register's counter shift/mask definitions.

## APIs And Register Blocks

### VF15 PCIe capability/configuration tail

Lines 36792-37175 finish the `BIF_CFG_DEV0_EPF0_VF15_1` PCI configuration-space macro block for virtual function 15, function 0, endpoint function instance 1:

- Device and link extended capability controls: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status registers.
- MSI and MSI-X capability fields: capability IDs, next pointers, MSI enable/multi-message/64-bit/per-vector-mask fields, MSI address/data/mask/pending fields, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- PCIe vendor-specific enhanced capability and header fields, plus two full-width scratch registers.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four header-log dwords, four TLP prefix-log dwords, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.

The error-status groups expose masks for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic egress blocked, and TLP prefix blocked conditions. The same bit names appear in status, mask, and severity registers, so consumers must pair them with the intended register.

### AMDGFX MSI-X table decoder

Lines 37177-37563 define the `nbio_nbif_pciemsix_amdgfx_MSIXTDEC` block for 32 MSI-X vectors:

- `PCIEMSIX_VECT0` through `PCIEMSIX_VECT31` each have `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` registers.
- Low address fields start at bit 2 and use mask `0xFFFFFFFC`, matching MSI-X message-address alignment.
- High address and message-data fields are full-width `0xFFFFFFFF`.
- Each vector control register exposes a single `MASK_BIT` at bit 0.

This is a repeated generated table. The macro pattern is uniform for all 32 vectors, and the actual vector register offsets come from the matching offset header/default tables.

### AMDGFX MSI-X pending-bit array

Lines 37564-37568 define `nbio_nbif_pciemsix_amdgfx_MSIXPDEC`:

- `PCIEMSIX_PBA__PENDING_BITS` is a full-width 32-bit pending-bit window for MSI-X vector pending state.

### Port-specific PCIe directory block

Lines 37570-38671 cover `nbio_pcie_pswusp0_pciedir_p`, the port-side PCIe block:

- Port shell and transmit controls: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_CNTL`, requester ID, vendor data, outstanding non-posted request controls, TX sequence/replay/ACK latency, advertised/initial P/NP/CPL credits, credit status, and FCU thresholds.
- Flow-control and lane status: `PCIE_P_PORT_LANE_STATUS`, `PCIE_FC_P`, `PCIE_FC_NP`, and `PCIE_FC_CPL`.
- Error and RX controls: `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, expected sequence number, RX vendor-specific data, RX control 3, allocated P/NP/CPL credits, physical and transaction error injection, SR-IOV privilege control, and NAK counter.
- Link controller programming: `PCIE_LC_CNTL`, training control, link-width control, N_FTS, `PSWUSP0_PCIE_LC_SPEED_CNTL`, link-controller state registers 0-5, link-management control/status/mask, `PSWUSP0_PCIE_LC_CNTL2`, bandwidth-change control, CDR, lane control, LC control 3-7, forced coefficients, best equalization settings, forced equalization request coefficients, strap controls, L1 PM substates, port order, and BCH ECC control.

The fields represent low-level PCIe link bring-up, equalization, width/speed negotiation, credit accounting, error handling, and diagnostics. This header only defines bit layouts; it does not encode required training sequences, polling, or reset ordering.

### Global PCIe directory block

Lines 38674-39259 begin `nbio_pcie_pciedir`, the non-port-specific PCIe block:

- General registers: `PCIE_RESERVED`, `PCIE_SCRATCH`, NAK counters, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, TX tracking address/control/status, bandwidth by unit ID, `PCIE_CNTL2`, and `PCIE_RX_CNTL2`.
- Attribute and CI/bus controls: `PCIE_TX_F0_ATTR_CNTL`, `PCIE_TX_SWUS_ATTR_CNTL`, `PCIE_CI_CNTL`, and `PCIE_BUS_CNTL`.
- Additional link-controller state/status: `PCIE_LC_STATE6` through `PCIE_LC_STATE11`, `PCIE_LC_STATUS1`, `PCIE_LC_STATUS2`, `PCIE_LC_PM_CNTL`, and `PCIE_LC_PORT_ORDER_CNTL`.
- Diagnostics and sideband interfaces: write-protect control, RX/TX last-TLP dword windows, I2C register address/data expansion, config control, `PCIE_P_CNTL`, buffer/decoder/misc status, L0s FTS detect, RX action/drop/unsupported-request controls, SDP control, and SWUS slave attribute override control.
- Performance counter setup starts at `PCIE_PERF_COUNT_CNTL` and continues through `PCIE_PERF_COUNT0_SLV_NS_C_CLK` in this chunk. It includes global counter enable/shadow/reset, event selectors, high counter nibbles, and 32-bit counter windows for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, and the first visible SLV_NS_C_CLK counter.

The line range ends before the body of `PCIE_PERF_COUNT1_SLV_NS_C_CLK` and before event port-selection registers.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header and uses register helper macros or direct bit operations to combine `*_SHIFT` and `*_MASK` symbols with offsets from `nbio_6_1_offset.h`.

The implicit hardware flows represented by field names include:

- PCIe capability programming for VF15: link speed control/status, MSI/MSI-X setup, AER status/masking/severity, ATS, and ARI.
- MSI-X interrupt flow: program vector message address/data, mask or unmask individual vectors, and inspect pending bits.
- PCIe transmit/receive flow: requester IDs, outstanding requests, sequence numbers, replay timers, ACK latency, flow-control credits, NAK counters, packet drop/UR policy, and last-TLP capture.
- Link-controller flow: training enable, lane-width/speed negotiation, equalization coefficients, L1 PM substates, link-management interrupts/status, and port-order/lane controls.
- Error and diagnostic flow: error injection controls, credit error state, BCH ECC controls, buffer/decoder/deskeW/symbol-unlock status, and AER status/mask/severity bits.
- Performance-counter flow: select events, enable/reset global counters, capture high/low counter values, and choose clock-domain-specific counters.

Ordering constraints, write-one-to-clear semantics, self-clearing bits, and polling requirements are not represented by these constants.

## State

This chunk defines immutable compile-time constants. The runtime state represented by the constants falls into several groups:

- Configuration state: PCIe link target speed/compliance/deemphasis, MSI/MSI-X enable and vector mask bits, AER masks/severity, ATS/ARI enable fields, TX/RX policy overrides, outstanding request limits, credit thresholds, link training/equalization controls, L1 PM substate timers, bus/config controls, SDP/SWUS attributes, and performance-counter event selection.
- Live status state: link status/equalization status, AER correctable and uncorrectable status, MSI/MSI-X pending state, TX/RX credit status, port lane status, NAK counters, LC state/status registers, link-management status, RX/TX last-TLP windows, buffer/decoder/misc physical-layer status, and performance-counter values.
- Interrupt/error state: correctable and uncorrectable PCIe error bits, link-management interrupt/mask/control fields, error injection enables, RX drop/unsupported-request handling controls, and status bits for replay/credit/decoder/overflow conditions.
- Data/value windows: MSI/MSI-X message addresses and data, header/TLP-prefix logs, vendor scratch/data registers, TX tracking addresses, full-width last-TLP capture dwords, I2C expanded register data, and per-clock-domain performance counters.

Because all symbols are untyped preprocessor constants, consumers must use the correct register width and must not mix same-named field concepts across status, mask, control, and severity registers.

## Dependencies

- Depends on matching NBIO 6.1 offset/default/SMN headers for register addresses, default values, and access domains: `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h`.
- Depends on AMDGPU register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Directly included by NBIO/MXGPU/Vega code visible in this repository, including `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h`.
- Depends on PCIe and MSI/MSI-X hardware semantics from NBIO 6.1 specifications. The generated naming overlaps with other ASIC generations and with NBIF/PCIE headers, so generation consistency matters.
- Depends on adjacent chunks for complete boundary registers: the first visible register starts before this range, and the last visible register continues after this range.

## Risks

- The chunk starts mid-register. `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` shift definitions and early masks are before line 36792, so this chunk alone is incomplete for that register.
- The chunk ends on the `PCIE_PERF_COUNT1_SLV_NS_C_CLK` comment; its `COUNTER1` shift and mask definitions are after line 39259.
- Repeated generated blocks create copy/generation risk. The 32 `PCIEMSIX_VECT<n>` groups are uniform, and a single bad mask or offset pairing could affect one interrupt vector while compiling normally.
- Field names such as `*_MASK` can produce macro names ending in `_MASK_MASK` when the hardware field itself is a mask field. This is expected in generated AMD headers but easy to misread in manual code.
- Full-width and high-bit masks such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFF000000L` require unsigned 32-bit register handling. Signed intermediates or narrower types can cause truncation or sign-extension bugs.
- Error status, clear, injection, reset, and enable bits may have write-side effects not visible in this header. Treating them as ordinary read/modify/write fields can break PCIe error handling or link training.
- Cross-generation macro collisions are possible because many PCIE register/field names are reused in `bif`, `nbif`, `nbio`, and `pcie` generated headers. Include ordering and ASIC-specific tables must keep the intended generation selected.
- Manual edits to this generated file are fragile because offset, default, and related mask headers must remain synchronized with the same hardware source data.

## Unresolved Cross-Chunk References

- Lines before 36792 contain the start of `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2`, including capability `*_SHIFT` definitions and masks through `ATOMICOP_ROUTING_SUPPORTED_MASK`.
- Earlier chunks likely contain the preceding VF15 PCI config registers, including the first part of the PCIe capability, device, link, and slot structures.
- Lines after 39259 contain the `PCIE_PERF_COUNT1_SLV_NS_C_CLK` shift/mask definitions and the following performance-counter event port-selection registers.
- Runtime sequencing for NBIO 6.1 link training, MSI/MSI-X programming, AER handling, SR-IOV/MXGPU setup, performance-counter use, and register access domain selection must be resolved in consuming source files such as `nbio_v6_1.c`, `mxgpu_ai.c`, Vega powerplay includes, and any shared AMDGPU register helper code.
