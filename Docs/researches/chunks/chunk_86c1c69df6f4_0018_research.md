# Chunk Research: chunk_86c1c69df6f4_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`  
Line range: `42197-44542`

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It defines C preprocessor constants for AMD display hardware register fields; it does not define executable code, storage, structs, enums, or callable functions.

The range starts inside the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` macro group, after the earlier shift definitions and the first generic frame-update masks, and ends inside the `DP_AUX4_AUX_DPHY_TX_STATUS` group. The next visible lines after the requested range continue with `DP_AUX4_AUX_DPHY_RX_STATUS`, `DP_AUX4_AUX_GTC_SYNC_CONTROL`, `DP_AUX4_AUX_GTC_SYNC_ERROR_CONTROL`, and `DP_AUX4_AUX_GTC_SYNC_CONTROLLER_STATUS`, so the AUX4 block is only partially visible here.

Macros follow the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the mask used to isolate or compose that field.

## APIs And Data Defined

The chunk exports preprocessor constants that downstream AMDGPU display code can include through this header. These constants are hardware ABI-like field names rather than conventional APIs.

Visible register families include:

- `VPG1` tail fields for generic packet frame update, then complete `VPG1` immediate update, generic status, memory power, ISRC data access, ISRC data bytes, and MPEG info fields.
- `DME2`, `DME3`, and `DME4` metadata engine controls and memory power controls under `dce_dc_dio_dig2_dme_dme_dispdec`, `dce_dc_dio_dig3_dme_dme_dispdec`, and `dce_dc_dio_dig4_dme_dme_dispdec`.
- Complete `VPG2`, `VPG3`, and `VPG4` generic packet field groups under their corresponding DIG VPG address blocks.
- `DP_AUX0`, `DP_AUX1`, `DP_AUX2`, and `DP_AUX3` complete AUX register field groups for AUX control, software control, arbitration, interrupts, software and link-service status/data, DPHY TX/RX controls and status, GTC sync controls/status, and PHY wake control.
- `DP_AUX4` AUX control through `DP_AUX4_AUX_DPHY_TX_STATUS`; its later RX status, GTC sync, and PHY wake groups are outside this range.

The VPG blocks define packet payload access and update behavior:

- Generic packet access/data fields select an indexed byte window and pack four data bytes into one register.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL` define `VPG_GENERIC0` through `VPG_GENERIC14` request bits at shifts `0x0-0xe` and matching pending bits at shifts `0x10-0x1e`.
- Generic status exposes lock, conflict occurred, and conflict clear bits.
- Memory power fields expose light-sleep disable/force and memory power state.
- ISRC and MPEG info fields provide indexed ISRC bytes and MPEG metadata bytes/update flags.

The DME blocks define metadata engine state:

- `METADATA_HUBP_REQUESTOR_ID`, engine enable, stream type, doorbell pending/taken/clear/disable, and missed-transmission/clear fields.
- Memory control fields for force, disable, state, and default low-power state.

The AUX blocks define DisplayPort AUX transaction and physical-layer state:

- `AUX_CONTROL` fields cover request action/address, reply and HPD selection, timeout controls, FIFO clear, reset, and sync/error clears.
- `AUX_SW_CONTROL` and `AUX_ARB_CONTROL` fields control software requests, low-speed requests, arbitration status, and ownership handoff between SW and DMCU-style users.
- `AUX_INTERRUPT_CONTROL` defines done interrupts, ACKs, masks, and GTC sync lock/error interrupt control.
- `AUX_SW_STATUS` and `AUX_LS_STATUS` define completion, request, timeout, overflow, HPD disconnect, partial-byte, invalid symbol/start/stop/sync, reply-byte-count, arbitration, CP IRQ, updated, and updated-ACK fields.
- `AUX_SW_DATA` and `AUX_LS_DATA` define byte data, index, read/write, and autoincrement controls.
- DPHY control/status fields define TX reference/rate/divider, precharge timing, output-enable timing, RX windows, detection thresholds, timeout length, TX active/state/half-symbol period, and RX state/period details where fully visible.
- GTC sync groups for AUX0-AUX3 define enable/configuration, error thresholds/retry controls, controller status, sync status/phase/offset/error counters, and PHY wake count control.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor only substitutes constants at compile time.

The implicit consumer flow is:

1. Driver code selects a hardware instance such as `VPG3`, `DME4`, or `DP_AUX2`.
2. It pairs address macros from sibling generated register headers with the shift/mask macros defined here.
3. Register helper macros use the mask and shift to pack values for MMIO writes or extract fields from MMIO reads.
4. The hardware block then observes or changes state: packet update scheduling, metadata engine operation, AUX transactions, interrupt status/acknowledgement, DPHY timing, GTC sync, or low-power memory/PHY behavior.

This header performs no validation, locking, branching, polling, waiting, or MMIO access by itself.

## State And Data Effects

The macros have no direct side effects. They describe bit layout for hardware state manipulated elsewhere.

State represented in this chunk includes:

- VPG generic packet payload bytes, frame/immediate update requests, pending update status, conflict flags, memory power, ISRC bytes, and MPEG info update state for VPG1-VPG4.
- DME metadata stream configuration, HUBP requestor selection, doorbell handshake state, missed-transmission state, and DME memory power state for DME2-DME4.
- AUX0-AUX4 software and low-speed AUX request setup/status, arbitration ownership, interrupt status/mask/ack bits, FIFO/data-window fields, DPHY timing controls, DPHY TX/RX status, and for AUX0-AUX3 complete GTC synchronization and wake counter state.

Correctness depends on each `_MASK` matching the intended field width and each `__SHIFT` matching the mask lsb. The generated header itself has no static assertions to enforce that relationship.

## Dependencies

This chunk depends on the larger generated AMD ASIC register ecosystem:

- File-level include guards, generation metadata, and many related macro groups are outside the requested line range.
- Register address macros for the named registers live in sibling generated headers, not in this `_sh_mask.h` slice.
- AMD display code consumes these names through register-field tables and low-level read/modify/write helpers.
- Exact macro names, instance numbers, field spellings, and value widths are part of the local hardware contract expected by downstream code.
- The authoritative source for these values is the hardware register database or generator that emitted the file; that source is not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It starts after the beginning of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` and ends before the rest of the AUX4 DPHY/GTC/PHY wake definitions.
- Repeated VPG2-VPG4, DME2-DME4, and DP_AUX0-DP_AUX4 macro families are mechanically similar. A one-character instance mismatch can compile cleanly while programming the wrong hardware block.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and immediate-update groups use two parallel bit ranges: request bits at `0x0-0xe` and pending bits at `0x10-0x1e`. Consumers must not confuse command bits with status/pending bits.
- DME doorbell and missed-transmission clear fields appear beside status fields. Incorrect mask use can acknowledge or clear hardware events unexpectedly.
- AUX interrupt/status groups contain ACK, mask, done, updated, CP IRQ, timeout, invalid-receive, and HPD disconnect fields. Mixing status and ACK masks can lose interrupt state or cause stuck polling loops in consuming code.
- AUX arbitration fields include duplicated request and pending request masks for SW and DMCU users. Consumers must interpret the shared mask values according to register semantics, not assume the names imply independent bits.
- DPHY timing fields affect AUX electrical/protocol behavior. Incorrect shifts or masks for precharge, receive windows, timeout lengths, thresholds, or half-symbol periods can break DisplayPort AUX communication without a compiler-visible failure.
- GTC sync fields for AUX0-AUX3 contain enable, lock, maintenance, error, offset, phase, and counter state. Bad field constants could misreport sync lock or hide synchronization errors.
- Hex constants carry an `L` suffix and are intended as 32-bit register masks in C expressions. Mechanical rewrites should preserve the generated values and suffix style.

## Unresolved Cross-Chunk References

- Lines before `42197` contain the start of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including its register comment, all shift definitions, and the first `VPG_GENERIC0` through `VPG_GENERIC4` frame-update masks.
- Lines after `44542` continue `DP_AUX4_AUX_DPHY_TX_STATUS` with the next AUX4 groups: RX status, GTC sync control/error/controller status/sync status, and likely PHY wake controls.
- Register address definitions for every visible register are outside this chunk and must be matched from sibling ASIC register headers.
- The driver code that sequences VPG packet programming, DME metadata engine programming, and AUX transaction/interrupt/GTC sync handling is outside this generated mask header.
- Hardware documentation or generator inputs are required to independently verify the generated mask/shift values.
