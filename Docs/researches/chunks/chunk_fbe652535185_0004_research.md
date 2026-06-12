# Chunk Research: chunk_fbe652535185_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 7586-10085

## Scope

This chunk is a generated-style slice of the DCN 3.2.1 register shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, storage, inline helpers, conditionals, or executable statements appear in the requested range.

The range contains 2,112 `#define` lines: 1,055 `__SHIFT` macros and 1,057 `_MASK` macros. The two-extra mask count is caused by chunk boundaries: line 7586 starts after two `HUBPRET0_HUBPRET_READ_LINE_STATUS` shift definitions that belong to masks still visible in this chunk, and line 10085 ends at a complete `HUBPREQ3_PREFETCH_SETTINGS` register before the next register starts.

The visible address blocks cover the tail of `HUBPRET0`, complete cursor and HUBP/HUBPREQ/HUBPRET groups for pipes 1 and 2, the start of pipe 3 HUBP/HUBPREQ groups, and complete cursor groups for cursor instances 0, 1, and 2.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field inside a hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.
- Register names are instance-qualified, for example `HUBP1_DCHUBP_CNTL`, `HUBPREQ2_DCSURF_FLIP_CONTROL`, `HUBPRET1_HUBPRET_INTERRUPT`, and `CURSOR0_2_CURSOR_CONTROL`.

Major visible register families:

- Tail of `HUBPRET0_HUBPRET_READ_LINE_STATUS`: read-vblank/read-line status bits for pipe 0, but only part of the register definition is inside this chunk.
- `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2`: cursor enable/mode/pitch/lines-per-chunk, surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power state, DMDATA address/control/QoS/status, and software DMDATA payload controls.
- `HUBP1`, `HUBP2`, and `HUBP3`: surface format/address/tiling configuration, primary/secondary luma and chroma viewport geometry, request-size configuration, blank/reset/underflow/timeout/VTG control, clock-gating status/control, VM page configuration, MALL selection/sub-viewport configuration, DCFCLK/DPPCLK measurement windows, and MALL status bits.
- `HUBPREQ1` and `HUBPREQ2`: surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, TMZ/DCC controls, flip controls and flip interrupts, in-use and earliest-in-use address readbacks, expansion modes, TTU/QoS controls, VM aperture/TLB controls, prefetch/vblank/flip/nominal delivery timing parameters, cursor delivery settings, memory power controls/status, UCLK p-state force bits, and request-status registers.
- `HUBPRET1` and `HUBPRET2`: DET buffer/crossbar control, memory power controls/status, read-line control windows, read-line interrupt bits, read-line values, and read-line status bits.
- Start of `HUBPREQ3`: this chunk includes surface pitch/address/control, flip/in-use/TTU/VM controls, blank offsets, destination timing, and `HUBPREQ3_PREFETCH_SETTINGS`; later prefetch/chunk timing registers are outside this range.

The instance groups are highly regular. For example, `HUBPREQ1_*` and `HUBPREQ2_*` expose the same field layout for equivalent register names, and cursor instances `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2` use the same register/field shape.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an already-open `HUBPRET0_HUBPRET_READ_LINE_STATUS` register.
2. Define cursor0 for pipe 0.
3. Define HUBP, HUBPREQ, HUBPRET, and cursor0 blocks for pipe 1.
4. Define HUBP, HUBPREQ, HUBPRET, and cursor0 blocks for pipe 2.
5. Start HUBP and HUBPREQ blocks for pipe 3.

Runtime control flow lives in consumers that include this header and the matching offset header, build register tables, and then issue `REG_READ`, `REG_WRITE`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT` operations against the selected pipe instance.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly determine how later code mutates display hardware state. Fields in this range affect cursor programming, DM data delivery, HUBP blanking/reset/underflow state, surface geometry and tiling, memory request sizing, VM/TLB behavior, DCC/TMZ metadata behavior, flip/pending/interrupt handling, TTU and QoS timing, prefetch/vblank/flip delivery timing, MALL usage, memory power management, UCLK p-state forcing, and read-line/vblank interrupt/status reporting.

Because this is the shift/mask half of the register contract, it must stay synchronized with `dcn_3_2_1_offset.h`. A correct mask paired with a wrong register offset, or a correct offset paired with a wrong mask, can still program unrelated bits in the display pipeline.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn/dcn_3_2_1_offset.h` and this `dcn/dcn_3_2_1_sh_mask.h`.
- Register-table construction in DCN resource code uses token-pasting macros such as `SR`, `SRI`, and `BASE(...)` to combine offset macros with base addresses. This chunk supplies only field shifts and masks, not offsets.
- HUBP register and field list macros live in shared HUBP headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h`, `dcn20_hubp.h`, and `dcn32_hubp.h`. They use `HUBP_SF(<register>, <field>, mask_sh)` style token pasting that depends on the exact names defined here.
- HUBP runtime code in `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/` consumes these fields through register helpers for blanking, underflow clear/status, VTG selection, flip programming, cursor programming, MALL handling, and read-line waits.
- DMUB command structures reference some cursor field names, especially `CURSOR0_0_*`, for firmware-facing cursor state serialization.
- The authoritative source for numeric shifts/masks is external generated ASIC register metadata; this file alone does not prove silicon-level correctness.

## Risks And Invariants

- The core invariant is exact `__SHIFT`/`_MASK` pairing for each field. Consumers rely on these names through token pasting; a rename or suffix mismatch can break compilation, while a numeric mismatch can silently corrupt register programming.
- Boundary risk: line 7586 begins inside `HUBPRET0_HUBPRET_READ_LINE_STATUS`. The `PIPE_READ_VBLANK__SHIFT` and `PIPE_READ_LINE0_INSIDE__SHIFT` macros are immediately before the requested range, while their masks are visible here.
- Boundary risk: line 10085 ends before `HUBPREQ3_PREFETCH_SETTINGS_C` and the rest of the `HUBPREQ3` timing block, so pipe 3 is only partially described in this chunk.
- Pipe instance repetition is an important generated-header invariant. `HUBP1/2/3`, `HUBPREQ1/2/3`, `HUBPRET1/2`, and `CURSOR0_0/1/2` names differ mostly by instance number; copy or generation errors can compile but target the wrong field layout.
- Many fields are status, clear, pending, or interrupt-control bits, such as underflow clear/status, flip interrupt clear/status, DMDATA fault/underflow clear, and read-line interrupt bits. Treating read-only/status fields as writable, or clear bits as persistent state, would be a consumer-side bug not visible from the macro names alone.
- Several fields control memory power, clock gating, MALL behavior, VM/TLB access, and UCLK p-state forcing. Incorrect masks in these areas could produce hangs, underflows, memory faults, or display corruption rather than simple feature failure.
- Address and metadata fields use split low/high registers and sometimes VMID bits in the high register. Width mistakes can truncate addresses or smear VMID bits into address fields.
- Luma/chroma suffixes (`_C`) and primary/secondary surface/meta names are easy to confuse. The chunk itself cannot validate that higher-level format logic selects the correct luma/chroma fields.

## Unresolved Cross-Chunk References

- The start of `HUBPRET0_HUBPRET_READ_LINE_STATUS` is before this chunk, including two shift macros needed to fully pair with visible masks.
- The rest of `HUBPREQ3` follows this chunk, starting with `HUBPREQ3_PREFETCH_SETTINGS_C` and continuing into vblank, flip, nominal, per-line delivery, cursor, memory-power, p-state, and status registers.
- `HUBPRET3`, `CURSOR0_3`, and later pipe instances are outside this range.
- The file-level license, include guard, earlier register groups, later register groups, and final `#endif` are outside this chunk.
- The matching `dcn_3_2_1_offset.h` offsets and all absolute MMIO base-address calculations are outside this chunk.
- Actual sequencing requirements for flip updates, MALL transitions, VM/TLB programming, underflow clearing, DMDATA submission, cursor updates, and read-line interrupt waits are implemented in consumer driver code and hardware documentation, not in this macro-only slice.
