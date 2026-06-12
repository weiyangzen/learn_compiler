# Chunk Research: chunk_25700c578c56_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`
Line range: 2562-2992

## Scope

This chunk is the final generated register-field mask segment for SDMA0 4.2. It contains only C preprocessor constants and the closing `#endif` for the file include guard. There are no functions, structs, enums, inline helpers, executable statements, branches, or direct runtime side effects.

The visible range contains 331 `#define` entries: 165 `__SHIFT` constants and 166 `_MASK` constants. It starts mid-register at `SDMA0_RLC5_DUMMY_REG__DUMMY_MASK`, continues through the tail of RLC5, all visible RLC6 queue field definitions, all visible RLC7 queue field definitions, and ends with the header guard terminator.

## APIs And Exported Surface

The exported surface is the generated macro namespace for SDMA0 RLC compute queue register bitfields:

- `SDMA0_RLC<n>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware field.
- `SDMA0_RLC<n>_<REGISTER>__<FIELD>_MASK`: register-width mask for the same field.

Visible RLC5 coverage is the tail of that queue block:

- `DUMMY_REG` full-width dummy field mask, with its shift outside the chunk.
- WPTR poll address high/low fields, where low addresses are 4-byte aligned via shift `0x2` and mask `0xFFFFFFFC`.
- `RB_AQL_CNTL` fields for AQL enable, AQL packet size, and packet step.
- `MINOR_PTR_UPDATE` enable bit.
- `MIDCMD_DATA0` through `MIDCMD_DATA8`, each full-width data fields.
- `MIDCMD_CNTL` fields for data validity, copy mode, split state, and preempt allowance.

RLC6 and RLC7 each expose the same queue programming surface:

- Ring buffer setup: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, and RPTR/WPTR poll address fields.
- Indirect buffer setup: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, and `SKIP_CNTL`.
- Queue state/status: `CONTEXT_STATUS`, `STATUS`, `DOORBELL`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Context save/preemption fields: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, and mid-command `MIDCMD_*` registers.
- AQL/minor pointer controls: `RB_AQL_CNTL` and `MINOR_PTR_UPDATE`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated hardware register layout:

1. Complete the last fields of `SDMA0_RLC5`.
2. Define a full repeated register-field map for `SDMA0_RLC6`.
3. Define a full repeated register-field map for `SDMA0_RLC7`.
4. Close the `_sdma0_4_2_0_SH_MASK_HEADER` include guard.

Runtime behavior is supplied by AMDGPU code that includes this header and combines these masks/shifts with register access helpers such as field packing/extraction and MMIO read/modify/write operations.

## State And Data Model

This chunk models hardware register state only; it does not allocate or mutate software state.

The represented state includes:

- Ring buffer enablement, sizing, byte swapping, privilege, VMID assignment, and read-pointer writeback policy in `RB_CNTL`.
- Ring/IB base addresses and pointer offsets. Several low-address fields deliberately mask off low bits (`0xFFFFFFFC`, `0xFFFFFFE0`, or `0x003FFFFC`) to encode hardware alignment requirements.
- Write-pointer polling controls, including enable bits, swap, F32 polling, polling frequency, idle-poll count, and WPTR poll memory address.
- Doorbell enable/captured state, doorbell log data, and doorbell offset.
- Context status bits for selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable state.
- IB preemption, context save area addresses, outstanding read/write watermarks, AQL packet controls, and mid-command save/restore data.

Most masks are 32-bit values with an `L` suffix. Consumers should continue using the existing unsigned register access idioms so high-bit masks and full-width masks are not misinterpreted through signed arithmetic.

## Dependencies

- The file-level include guard and address-block context begin before this chunk; line 2992 is only the closing guard.
- Register address macros are not defined here. The matching companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_offset.h`, where the corresponding RLC5 addresses around `mmSDMA0_RLC5_*`, RLC6 addresses around `mmSDMA0_RLC6_*`, and RLC7 addresses around `mmSDMA0_RLC7_*` are defined.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes both `sdma0/sdma0_4_2_offset.h` and this mask header. In that source, visible golden settings reference RLC5-RLC7 `RB_RPTR_ADDR_LO` and `RB_WPTR_POLL_CNTL` registers, while the general RLC stop/resume routines are mostly stubbed for compute queues in this driver version.
- Semantic interpretation depends on AMD SDMA hardware documentation and common AMDGPU register helper macros outside this chunk; the generated names do not encode read-only, write-one-to-clear, firmware-owned, or sequencing requirements.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits are high risk because a one-bit shift or mask error can silently misprogram SDMA compute queues.
- Queue-control fields are operationally sensitive: incorrect `RB_ENABLE`, `IB_ENABLE`, VMID, privilege, doorbell, preempt, or address field use can break queue scheduling or DMA command processing.
- Alignment masks are easy to misuse. Address values must be shifted/masked according to the macro pair, not treated as raw byte addresses in every field.
- RLC6 and RLC7 are mechanically repeated. That makes pattern auditing useful, but also means generator drift or accidental prefix substitution can create queue-specific errors that compile cleanly.
- The chunk closes the whole header. Any automated chunk merger must account for the fact that line 2992 is structural include-guard syntax, not another register definition.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning and most of `SDMA0_RLC5`, including `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT` immediately before this range and the earlier RLC5 ring, IB, status, doorbell, watermark, CSA, and preempt definitions.
- Earlier file context: contains the copyright/license header, `_sdma0_4_2_0_SH_MASK_HEADER` include guard open, address-block comment, and SDMA0/RLC0-RLC4 register-field definitions.
- Companion offset header: `sdma0_4_2_offset.h` supplies the `mmSDMA0_RLC5_*`, `mmSDMA0_RLC6_*`, and `mmSDMA0_RLC7_*` register addresses that pair with these masks/shifts.
- Runtime users: AMDGPU call sites outside this generated header decide which fields are read, written, preserved, or masked during hardware initialization, golden-register programming, debugging, and queue control.
