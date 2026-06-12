# Chunk Research: chunk_032012de49a2_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 12946-15544

## Scope

This chunk is a generated DCN 2.0 register-offset header slice. It contains only `#define` constants for memory-mapped display-controller register addresses and their matching `_BASE_IDX` selector constants. There are no functions, structs, inline helpers, or executable statements in the requested range.

The range starts inside the `dce_dc_dcio_dcio_uniphy0_dispdec` block at `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED13` and ends inside the `dce_dc_dpp5_dispdec_dscl_dispdec` block at `mmDSCL5_DSCL_2TAP_CONTROL`, so both boundaries split larger generated register families.

## APIs And Data Defined

- Defines 1,202 visible register offset macros and 1,201 visible `_BASE_IDX` macros, for 2,403 `#define` lines total in this chunk.
- Visible register offsets span `0x2935` through `0x3765`; every visible `_BASE_IDX` value is `2`.
- The public API surface is macro names consumed by AMDGPU DCN register-access code, typically through register lists, address translation helpers, and generated mask/shift headers in the same `asic_reg/dcn` family.
- DCIO UNIPHY coverage includes the tail of `UNIPHY0` reserved macro-control offsets and complete `UNIPHY1` through `UNIPHY6` reserved macro-control offset ranges. These are lane/link PHY related register names under the `mmDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` pattern.
- DSC coverage includes `DSC_TOP0` through `DSC_TOP5`, `DSCCIF0` through `DSCCIF5`, `DSCC0` through `DSCC5`, and `DC_PERFMON21` through `DC_PERFMON26`. Each DSC instance exposes top/debug controls, DSCCIF config registers, DSCC config/status/interrupt registers, PPS config registers, memory power control, error counters, rate-buffer fullness registers, and debug-bus rotation.
- DMCUB coverage defines firmware-visible display microcontroller registers: region offsets/top addresses, code-window base/top/offset registers, interrupt enable/status/ack/type registers, fault addresses, security/memory control, inbox/outbox ring metadata, timer registers, and scratch registers.
- Writeback/XFC coverage includes `MCIF_WB2_*` memory-client writeback registers, per-pipe `XFCP0` through `XFCP5` XFC buffer address/config/size registers, and global `MMHUBBUB_XFC*`/`XFC_MEM_PWR_CNTL` registers for XFC memory power, surface/write config, GPU base addresses, VM init values, backpressure timers, and monitor counters.
- DPP4 coverage includes DPP top control/soft reset/CRC/host-read macros, CNVC config macros, cursor macros, DSCL scaler and line-buffer macros, CM color-management macros, and `DC_PERFMON27` performance-counter macros.
- DPP5 coverage begins with DPP top, CNVC config, cursor, and the first DSCL5 scaler-control macros. The DSCL5 block continues beyond this chunk.

## Control Flow

There is no local control flow. The macros become compile-time numeric constants used by code outside this header when reading, writing, polling, or programming hardware registers.

The implicit runtime flow is hardware-programming flow in the display driver:

- Display initialization and power-management paths select a DCN register set for the ASIC.
- Register access wrappers combine the `mm...` offset macro with the associated base index to address the correct MMIO aperture.
- Higher-level DC code sequences register writes for PHY/link setup, DSC compression setup, DMCUB firmware communication, writeback/XFC buffer setup, DPP scaling/color programming, cursor setup, and performance monitoring.
- Hardware state then changes outside the C control-flow graph; this header only supplies addresses for those state transitions.

## State And Data Effects

- This chunk mutates no C state and allocates no storage; all symbols are preprocessor macros.
- The constants indirectly affect hardware state wherever included by DCN code. A wrong offset can cause reads/writes to hit the wrong display block, corrupting link PHY setup, DSC compression parameters, DMCUB mailboxes, writeback buffers, XFC state, DPP scaling/color state, cursor state, or perfmon counters.
- `_BASE_IDX` constants are part of the addressing contract. In this range they all resolve to base index `2`; consumers must preserve pairing between each register macro and its `_BASE_IDX` macro.
- Instance numbering is encoded in macro names and address-block comments. Repeated blocks such as `DSCC0..5`, `XFCP0..5`, `DPP4`, and `DPP5` rely on positional and naming consistency for generated register-table consumers.

## Dependencies

- Depends on inclusion by AMDGPU DCN C sources and headers that expect `mm...` register-offset macros for DCN 2.0 ASICs.
- Depends on companion generated headers for bit masks and shifts, since this file provides offsets but not field definitions.
- Depends on register-access infrastructure elsewhere in the AMDGPU driver to interpret `_BASE_IDX` values, compute MMIO addresses, and issue reads/writes.
- The visible address-block comments name hardware IP blocks, not C symbols: DCIO UNIPHY, DSC/DSCC/DSCCIF, DC perfmon, DMU/DMCUB, MMHUBBUB MCIF writeback, XFC/XFCP, DPP top, CNVC, DSCL, and CM.
- Cross-version DCN offset headers, such as nearby `dcn_2_1_0_offset.h` and `dcn_3_0_*_offset.h`, define related but not necessarily identical register maps. Consumers must select the header matching the ASIC generation.

## Risks And Invariants

- The chunk is not syntactically meaningful as an isolated logical register map because it starts in the middle of the UNIPHY0 reserved range and stops in the middle of DSCL5.
- Register macro names and numeric offsets must stay aligned. Renaming, deleting, reordering, or deduplicating generated macros can break downstream register-table expansion even if C compilation still succeeds.
- `_BASE_IDX` macros are as important as the offsets. Dropping a `_BASE_IDX` line can break code that constructs register lists with both macro forms.
- Reserved register names are still part of the ABI-like hardware map. They should not be treated as dead definitions merely because the names contain `RESERVED`.
- Repeated instance blocks must preserve their instance suffixes. For example, `DSCC5_*` and `DSCC4_*` have the same conceptual fields at different offsets; mixing suffixes would silently program the wrong DSC engine.
- Hardware-facing constants have high blast radius. An incorrect DMCUB mailbox, MCIF writeback buffer, or XFC base-address offset could produce firmware communication failures, display corruption, GPU faults, or difficult-to-debug hangs.
- The file appears generated. Manual edits are risky unless regenerated from the authoritative register database and validated against the matching mask/shift headers.

## Unresolved Cross-Chunk References

- Lines before 12946 contain the beginning of the UNIPHY0 address block, including `RESERVED0` through `RESERVED12`.
- Lines after 15544 contain the rest of the DSCL5 scaler/register block and later DPP5 color-management/perfmon blocks.
- Field-level meanings, bit positions, and legal values for these registers are not present in this offset header; they are expected in companion mask/shift headers or hardware documentation.
- Actual call sites that use these macros are outside this chunk, so the exact runtime sequences for link setup, DSC programming, DMCUB messaging, writeback, XFC, DPP scaling, and color management must be resolved in driver source files.
- The generation source for this register map is not visible in the requested range, so authoritative validation of offsets must come from adjacent generated headers or the upstream AMD register database.
