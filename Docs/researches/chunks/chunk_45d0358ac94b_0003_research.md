# Chunk Research: chunk_45d0358ac94b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`  
Line range: 7583-8127

## Scope

This chunk is the final slice of `bif_3_0_sh_mask.h`. It contains generated preprocessor constants for AMD BIF 3.0 register field masks and bit shifts, then closes the header guard with `#endif` at line 8127. There are no C functions, structs, runtime branches, or direct MMIO accesses in this chunk; its public surface is the set of `#define` names consumed by AMDGPU register programming code together with matching register address definitions from companion headers such as `bif_3_0_d.h`.

## APIs and Exports

The exported API is macro-only. Each register field normally has two constants:

- `<REGISTER>__<FIELD>_MASK`, a literal bit mask, usually suffixed with `L`.
- `<REGISTER>__<FIELD>__SHIFT`, the least-significant bit position used to pack or unpack that field.

Major register groups visible in this chunk:

- `PCIE_PRBS_*` at lines 7583-7623: PRBS error counters 4-9, freerun, high/low bit count, PRBS misc control, PRBS status, and user pattern fields.
- `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, and related reserved/scratch definitions at lines 7624-7661: link-control and miscellaneous strap fields for lane reversal, lane negotiation, compliance, skip/FTS counts, OBFF, extended format, and E2E prefix support.
- `PCIE_RX_CNTL2`, `PCIE_RX_CNTL3`, and `PCIE_RX_CNTL` at lines 7664-7733: receive-side ignore/error-policy fields, NAK generation controls, completion timeout fields, and PASID/ATS/Page Request-related unsupported-request controls.
- `PCIE_RX_CREDITS_*`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_LAST_TLP*`, `PCIE_RX_NUM_NAK*`, and `PCIE_RX_VENDOR_SPECIFIC` at lines 7734-7763: RX credit allocations, sequence tracking, last received TLP capture, NAK counters, and vendor-specific status/data fields.
- `PCIE_STRAP_F0`, `PCIE_STRAP_F1`, `PCIE_STRAP_F2`, and reserved `PCIE_STRAP_F3` through `PCIE_STRAP_F7` at lines 7766-7853: per-function strap capability bits for enable, legacy device type, MSI, VC, DSN, AER, ACS, BAR, power, DPA, ATS, page request, and PASID on functions 0-2; functions 3-7 are represented as full-width reserved fields.
- `PCIE_STRAP_I2C_BD`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_MISC`, and `PCIE_STRAP_PI` at lines 7854-7891: I2C debug strap fields, compliance and master completion timeout fields, link/PASID/FLR/64-bit addressing/reversal straps, and simulation/test toggle fields.
- `PCIE_TX_*` at lines 7892-8003: TX ACK latency, TX control behavior, credit advertised/init/status registers, replay timer/count, requester ID, outstanding non-posted request control, TX sequence numbers, last TLP capture, and vendor-specific TX data.
- `PCIE_WPR_CNTL` at lines 8004-8017: warm/power reset enable fields for hot reset, link down/disable, correctable reset, register reset, sticky reset, and PHY reset.
- `PEER[0-3]_FB_OFFSET_*` and `PEER_REG_RANGE[0-1]` at lines 8018-8049: peer framebuffer offset high/low fields, peer enable bits, and peer register aperture start/end fields.
- `SLAVE_HANG_ERROR`, `SLAVE_HANG_PROTECTION_CNTL`, and `SLAVE_REQ_CREDIT_CNTL` at lines 8050-8075: hang-source status bits, hang-protection timer selection, and request-credit allocations for SRBM, VGA, HDP, ROM, AZ, and XDMA.
- `SMBCLK_PAD_CNTL`, `SMBDAT_PAD_CNTL`, and `SMBUS_BACO_DUMMY` at lines 8076-8125: SMBus clock/data pad configuration fields and a full-width BACO dummy data register.

## Control Flow

There is no executable control flow in this chunk. All behavior is deferred to downstream code that includes this header and combines these masks/shifts with register read-modify-write helpers. The only preprocessor control-flow element visible in the range is the terminating `#endif`, which closes the `BIF_3_0_SH_MASK_H` include guard opened earlier in the file.

At compile time, these macros provide constants. At runtime, any effective behavior depends on consumers choosing a matching register address, reading or constructing a 32-bit register value, applying the mask and shift, and writing the result through AMDGPU MMIO/indexed-register helpers.

## State Model

The chunk describes hardware state layouts rather than storing software state.

- PRBS state includes per-lane or per-counter error counts, lock/status bits, bit counters, data-rate selection, checker error masks, and user pattern control.
- PCIe RX state covers error-ignore policy, unsupported-request treatment for PASID/ATS/page-request message cases, completion timeout policy, sequence numbers, NAK counts, last TLP snapshots, and credit allocation.
- PCIe TX state covers ordering/snoop override controls, FC update timeout behavior, advertised and initialized credits for posted/non-posted/completion traffic, current credit status, credit error bits, replay counters/timers, requester ID, and outstanding NP request limits.
- Strap state describes capability/configuration bits sampled or exposed through strap registers, including function enables and capabilities such as MSI, AER, ACS, ATS, PASID, page request, DPA, BAR, VC, FLR, 64-bit master addressing, and lane reversal.
- Peer and slave-side state describes peer framebuffer apertures, peer register ranges, hang-source status, hang protection timing, and request-credit allocation across BIF clients.
- SMBus/BACO state describes pad electrical/configuration fields and a dummy BACO data register.

All masks in this chunk are 32-bit field masks. Several registers are full-width (`0xffffffffL`) or near-full-width fields, so callers must preserve unrelated bits explicitly when programming only one field.

## Dependencies

Visible local dependencies:

- The macros depend on the header guard and license/header context from earlier lines in the same file.
- Register address macros are not in this chunk. For BIF 3.0, matching names are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_d.h`, for example `ixPCIE_PRBS_MISC`, `ixPCIE_RX_CNTL`, `ixPCIE_STRAP_F0`, `ixPCIE_TX_CNTL`, `ixPCIE_TX_CREDITS_*`, `mmPEER0_FB_OFFSET_LO`, `mmSLAVE_REQ_CREDIT_CNTL`, `mmSMBCLK_PAD_CNTL`, `mmSMBDAT_PAD_CNTL`, and `mmSMBUS_BACO_DUMMY`.
- The naming convention matches other generated ASIC register headers in the same directory, including later BIF generations. Consumers must use the mask header that corresponds to the ASIC address header and hardware generation.

External dependencies are implicit: these constants are meaningful only with the AMDGPU register access layer and the BIF 3.0 hardware register specification. This file itself does not include helper macros, type declarations, or register access functions.

## Risks

- Address/mask generation mismatch: using these BIF 3.0 masks with a different generation's address header can silently program the wrong bits, especially where later generations add fields or shift PRBS bits differently.
- Read-modify-write hazards: many registers contain multiple independent fields. A consumer that writes a raw shifted field without preserving masked-off bits can alter unrelated hardware policy.
- Error masking risk: RX control fields with names like `RX_IGNORE_*` and `RX_PCIE_CPL_TIMEOUT_DIS` can suppress or disable detection/reporting of PCIe errors if set incorrectly.
- Strap/capability risk: `PCIE_STRAP_F*` and `PCIE_STRAP_MISC*` fields represent advertised or latched capabilities. Incorrect programming or interpretation can affect PCIe feature exposure such as PASID, ATS, AER, ACS, page request, FLR, and link configuration.
- Credit/deadlock risk: RX/TX credit fields and slave request-credit fields directly influence flow control. Incorrect values can cause underutilization, stalls, timeout behavior, or difficult-to-debug bus hangs.
- Full-width reserved fields: reserved registers and fields such as `PCIE_STRAP_F3__RESERVED_MASK` through `PCIE_STRAP_F7__RESERVED_MASK` expose masks but not semantics; software should avoid treating them as safe programmable state without specification support.
- Literal type variation: this chunk uses `L` suffixes on many masks. Consumers that mix signed arithmetic, non-32-bit assumptions, or narrow types may mishandle high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The chunk begins with `PCIE_PRBS_ERRCNT_4__PRBS_ERRCNT_4__SHIFT`; the matching `PCIE_PRBS_ERRCNT_4__PRBS_ERRCNT_4_MASK` appears immediately before this line range and must be covered by the previous chunk.
- Earlier chunks define the file-level include guard opening, preceding BIF 3.0 mask groups, and the first PRBS counter fields (`PCIE_PRBS_ERRCNT_0` through part of `PCIE_PRBS_ERRCNT_4`). They are needed for a complete whole-file macro inventory.
- This final chunk closes the header guard with `#endif`; merged research should note that the file is a generated constant header whose structure spans all chunks.
- Address definitions for registers in this chunk are outside this file, primarily in `bif_3_0_d.h`; merged research should connect these mask/shift definitions to their address counterparts rather than treating them as standalone MMIO locations.
