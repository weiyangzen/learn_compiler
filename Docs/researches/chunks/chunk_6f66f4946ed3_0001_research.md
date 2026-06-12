# Chunk Research: chunk_6f66f4946ed3_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 1-2462

## Scope

This chunk is the opening slice of the generated GC 9.4.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_gc_9_4_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfields.

The content is data-only preprocessor API: it has no functions, structs, enums, inline helpers, or executable statements. The visible address blocks are `didtind`, `gc_cpdec`, and the beginning of `gc_cppdec`. The chunk ends inside the `CP_INT_STATUS_RING2` register definition; the remaining `CP_INT_STATUS_RING2` masks, the next `CP_ME_F32_INTERRUPT` section, later register blocks, and the closing include guard are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The shift macros hold bit positions, while mask macros hold the corresponding already-shifted bit masks used by AMDGPU register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- This chunk has 2,157 visible `#define` lines: 1,086 `__SHIFT` definitions, 1,070 `_MASK` definitions, and one include-guard define.
- The macro names are grouped by hardware register comments. Each register usually has all field shifts first, then all field masks.
- Full-width data/status fields use `0xFFFFFFFFL` masks. Narrow address or pointer fields often use masks such as `0x000FFFFFL`, `0x0000FFFFL`, or aligned-address masks such as `0xFFFFFFFCL`.

Major visible register families include:

- `didtind` dynamic current/power throttling and EDC controls for SQ, DB, TD, and TCP blocks: control enable/reset bits, phase offsets, high-power thresholds, stall delay and release parameters, throttle policies, stall patterns, MPD scale factors, weights, EDC status/overflow/rolling power delta counters, performance counters, min/max power limits, and EDC thresholds.
- `gc_cpdec` command processor decode/status registers: CPC/CPF status and busy bits, stalled-state diagnostics, GRBM free counts, private-violation addresses, MEC and ME control bits, header dumps, scratch index/data, CE/DE counters, CP busy/stat registers, instruction pointers, context status, ROQ/STQ/MEQ thresholds and availability counters, ring read pointers, write-pointer delay/poll controls, command index/data, ROQ/CE queue status, and privilege interrupt debug bits.
- `gc_cppdec` command processor packet/decode and ring-management registers: EOP queue wait time, CPC MGCG sync control, interrupt info/address/PASID, virtualization and graphics error state, CPG/CPC/CPF UTCL1 controls, AQL SMM status, ring base/control/read-pointer/write-pointer registers, ring buffer size masks, write-pointer poll address, CP interrupt enable/status registers, device ID, pipe/ring priority controls, fatal error flags, VMID routing, doorbell control/ranges, UTCL1 error halt flags, ring 1/2 base/control/address/active fields, and per-ring interrupt enable/status groups.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through compile-time constants used by register-field accessor macros.

The usual consuming flow is:

1. GC 9.4.2 code includes `gc/gc_9_4_2_offset.h` and this matching `gc/gc_9_4_2_sh_mask.h`.
2. Driver code identifies a register with offset macros from the offset header and field macros from this header.
3. Helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` token-paste or reference `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The resulting values are used to pack, unpack, update, or test MMIO register values through SOC15/AMDGPU read/write paths.

Because this header supplies field layout rather than logic, a wrong constant changes later control flow indirectly: a register write can set the wrong bit, clear the wrong interrupt, reset the wrong CP engine, target the wrong ring doorbell setting, or misread diagnostic state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state fields. Consumers use them to read or update GPU MMIO state for DIDT/EDC power throttling, command processor queues, interrupt routing, ring buffers, doorbells, VMID assignment, UTCL1 behavior, and CP diagnostic counters.
- Several fields are write-control bits with direct state effects when consumed, for example enable/reset/halt/step bits in DIDT, MEC, ME, CP interrupt, ring buffer, and doorbell registers.
- Several fields are read-only or diagnostic by use pattern, for example busy/stalled status, event counters, overflow counters, error flags, instruction pointers, queue availability, and read/write pointer status fields.
- The header relies on paired shift/mask consistency. The mask must match the bit width implied by the shift, and helper macros assume both names exist for each field.

## Dependencies

- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`; both include this header with `gc/gc_9_4_2_offset.h`.
- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h` supplies register addresses; this file supplies only bitfield positions and masks.
- Consumers depend on AMDGPU/SOC15 register access infrastructure from files such as `amdgpu.h`, `soc15.h`, and `soc15d.h`.
- Field packing/unpacking depends on helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, which require exact macro naming.
- Hardware semantics are external to the header and come from the GC 9.4.2/Aldebaran register specification or generator inputs.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt power management, command processor scheduling, interrupt handling, VMID routing, doorbell programming, or diagnostic reads.
- Macro names are part of the API. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value is unchanged.
- Shift/mask pairs must stay synchronized. Adding only a shift or only a mask generally breaks helper use or causes incorrect packing/unpacking.
- Repeated register shapes across SQ/DB/TD/TCP and ring0/ring1/ring2 are intentional. A duplicate-value check must account for repeated hardware block templates rather than assuming copy-paste errors.
- Some identifiers preserve generated spelling, including `CP_CPC_BUSY_STAT__MEC1_SEMAPOHRE_BUSY_*` and `MEC2_SEMAPOHRE_BUSY_*`. Correcting spelling manually would be an API-breaking change unless all consumers and generated sources are updated together.
- `L`-suffixed hexadecimal constants are intended for C preprocessor use. Changing types or suffixes can affect warnings, sign extension, or helper macro behavior in 32-bit register operations.
- This chunk is not a standalone syntactically complete header: the include guard opens here and closes much later in the file.

## Unresolved Cross-Chunk References

- The requested range stops at line 2462 inside `CP_INT_STATUS_RING2`; its mask definitions start immediately after this chunk and are needed for complete ring2 interrupt status coverage.
- The next visible section after this chunk is `CP_ME_F32_INTERRUPT`, followed by more CP/MEC interrupt, power, ECC, context, and later address-block definitions.
- Absolute register access cannot be resolved from this chunk alone; the matching offset header and SOC15 base-address tables are required.
- The runtime paths that choose which of these fields to program are outside this header, mainly in GC 9.4.2 graphics and KFD Aldebaran support code.
- Later chunks must confirm the closing `#endif` for `_gc_9_4_2_SH_MASK_HEADER` and any remaining address-block transitions in the 33,003-line source file.
