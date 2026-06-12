# Chunk Research: chunk_9a9f21e90250_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 29651-32360

## Scope

This chunk is a generated-style AMD GC 11.0.3 register field shift/mask header slice. It contains only C preprocessor constants and register/address-block comments. There are no functions, structs, enums, variables, conditionals, loops, inline helpers, or direct MMIO operations in this requested range.

The chunk starts inside the `CP_ME_COHER_CNTL` register definition, with visible mask definitions but not the earlier `__SHIFT` definitions for the same fields. It then covers command processor coherency, graphics/RLC/GE/VGT/PA/SQ/SQC/GDS/SPI field groups, the complete visible `gc_cprs64dec` block for RS64 command processor register maps, then `gc_gl1dec`, `gc_chdec`, and the beginning of `gc_gl2dec`. It ends inside `GL2C_CTRL3`, with only the first visible `__SHIFT` fields for that register.

Visible address-block comments divide the latter part of the chunk into:

- `gc_cprs64dec`, covering MES, MEC, and GFX RS64 command processor register field maps.
- `gc_gl1dec`, covering GL1 arbitration, DRAM burst, GL1C control/status, and UTCL0 retry/status controls.
- `gc_chdec`, covering channel arbitration, burst, credit/delay, CHC/CHCG controls, and status fields.
- `gc_gl2dec`, covering GL2C control/status, address match, writeback invalidate, soft reset, cache metadata/compression controls, and the start of `GL2C_CTRL3`.

## APIs And Data Defined

The exported API is a flat generated macro surface:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Register comments such as `//GDS_ATOM_CNTL` and address-block comments such as `// addressBlock: gc_gl1dec` group the constants but do not compile into C symbols.

Major register families visible in this chunk:

- Command processor coherency and draw setup: `CP_ME_COHER_*`, `GRBM_GFX_INDEX`, `VGT_*`, `GE_*`, and `RLC_GPM_PERF_COUNT_*` macros define coherency base/size/status, per-SE/SA/WGP indexing and broadcast selection, primitive/index/instance controls, transform feedback memory, GE subgroup controls, user VGPR enables/data, stereo, primitive group allocation, and fast GS launch dimensions.
- PA/SQ/SQC and query/state registers: PA line stipple, screen extents, trap-screen counters, SQ thread-trace user data, SQC cache state, TA border-color base addresses, DB occlusion counters, and streamout/primitive counters are represented as packed field masks/shifts.
- GDS and GWS/OA register maps: GDS read/write addresses/data, burst operations, write completion, atomic control/completion/base/size/offset/src/dst/op/read fields, GWS resource controls/counters, ordered append counters/address/incdec/ring size, geometry shader and streamout counter fields.
- SPI shader processor interface controls: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, `SPI_CONFIG_CNTL_2`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL1/2`, and attribute ring base/size fields cover PS/VS/GS/ES/HS/CS configuration, CU/group limits, LDS/GDS enablement, GS throttle counters, and attribute ring sizing.
- `gc_cprs64dec` command processor RS64 maps: MES and MEC RISC-style register fields include program counters, interrupt routine/MTVEC/MIE/MIP/interrupt data, scratch/index/data, CSR-style status/cause/badaddr/cycle/time/instret/ISA/vendor/arch/impl/hart IDs, instruction pointer, data-cache controls, timer compare, doorbell controls, process quantum, general-purpose registers, local aperture/base/mask/instruction/scratch windows, performance counters, pending interrupts, and DC apertures 0-15. GFX RS64 mirrors many of these for two GFX instances with per-instance interrupt, MIP, timer, GP, instruction pointer, pending interrupt, and DC aperture sets.
- `gc_gl1dec` defines GL1 arbitration and status, DRAM burst mask/control, GL1I/GL1R clock-gating override, GL1C control/status, UTCL0 control/status/retry, and GL1C secondary control fields.
- `gc_chdec` defines CH arbitration, burst mask/control, client/channel credit and delay knobs, clock-gating override, VC5 enable, CHC/CHCG control fields, and detailed status bits for FIFO fullness, GL2 request/data stalls, busy flags, pending L2 requests, request tracker state, and VC0/VC1 source/input FIFO state.
- `gc_gl2dec` begins GL2C controls for cache sizing, rates, writeback margins, metadata and latency FIFO sizing, hit queue behavior, MDC settings, read/write coherency, probe/fill behavior, volatile enables, GCR arbitration, status/error bits, address match controls, writeback invalidate completion, soft reset, hash masks, metadata/compression controls, stalls, DCC/recompression options, and the first `GL2C_CTRL3` shifts.

## Control Flow

There is no local control flow. This chunk provides constants consumed by code elsewhere through token-pasted register access macros and generated register tables.

A typical consumer flow is:

1. Include the matching GC 11.0.3 offset/base-index header and this shift/mask header.
2. Name a register field through helper macros or explicit register programming code.
3. Expand the token-pasted `__SHIFT` and `_MASK` definitions from this file.
4. Use the values in read-modify-write helpers, polling paths, interrupt/status decode, or register table initialization.

The order of definitions is generated register-map order, not an executable programming sequence. Any required sequencing for cache flushes, RS64 reset/boot, interrupt acknowledgement, GDS atomic operations, SPI setup, GL1/GL2 cache controls, or channel status polling is external to this header.

## State And Data Effects

The chunk itself has no side effects and stores no runtime state. It is compile-time data.

The represented fields describe mutable hardware state and controls, including:

- Command processor coherency ranges, graphics index broadcast/instance selection, GE/VGT draw parameters, transform feedback buffers, primitive group controls, user VGPR state, and stereo/viewport related controls.
- Query and counter state for DB occlusion, GDS streamout counters, primitive-needed/primitive-written counters, GWS resources, ordered append counters, RLC GPM performance counters, and RS64 performance counters.
- GDS read/write/atomic state, including address, burst count, atomic base/size/offset, source operands, destination, operation selection, completion, and readback fields.
- MES/MEC/GFX RS64 microcontroller state: program counters, interrupt/vector CSRs, scratch registers, general-purpose registers, local and instruction aperture configuration, data-cache aperture configuration, timer compare registers, interrupt data, and pending interrupt state.
- SPI scheduling/configuration state such as wave limits, GS throttling, CU group limits, shader configuration bits, and attribute ring base/size.
- GL1, CH, and GL2 cache/channel controls and observable status: arbitration and burst controls, clock-gating overrides, FIFO fullness/busy flags, GL2 stalls, GL2 cache behavior, address matching, writeback invalidate completion, reset halt, metadata/compression behavior, and DCC error detection fields.

Because this is a mask/shift header, it does not distinguish read-only, write-only, write-one-to-clear, self-clearing, sticky, or reserved-preserve behavior. That behavior must come from the hardware spec or consuming code.

## Dependencies

- Corresponding register offsets and base/index values are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h` and related generated GC headers, outside this chunk.
- Consumers in the AMDGPU GC/GFX stack depend on these exact macro names and numeric values when programming GC 11.0.3 hardware registers through MMIO helpers.
- The macros are tied to generated register naming. Token-pasted users require the register prefix, field spelling, `__SHIFT`, and `_MASK` suffixes to remain exact.
- Many visible register groups are mirrored or repeated by instance: MES versus MEC RS64, GFX RS64 instance 0/1, DC aperture 0-15, GDS streamout counter sets 0-3, and GL/CH FIFO/status families. Consumers depend on those repetitions mapping to separate hardware instances or windows rather than being deduplicated.
- Legal field encodings, reset values, access permissions, reserved-bit write requirements, and hardware sequencing are not encoded here.

## Risks And Invariants

- Numeric fidelity is the central invariant. Incorrect masks or shifts compile cleanly but can write or read the wrong hardware bits.
- Each `_MASK` must align with its matching `__SHIFT` and intended field width. Multi-bit fields such as address high parts, sizes, queue/counter fields, GWS resource fields, process quantum values, priority counters, aperture modes, GCR arbitration controls, FIFO sizes, and status counts are especially sensitive.
- Boundary risk: the chunk begins with `CP_ME_COHER_CNTL` mask definitions whose matching shifts and register marker are before line 29651.
- Boundary risk: the chunk ends after the first six `GL2C_CTRL3` shift definitions; the remaining shifts and masks for `GL2C_CTRL3` continue after line 32360.
- Full-width masks such as `0xFFFFFFFFL` represent 32-bit payloads or readbacks. Narrowing them, changing suffixes, or treating them as signed values could break helper packing on different build targets.
- Handshake/status fields such as `DONE`, `COMPLETE`, `PENDING`, `INTERRUPT`, `ACK`, `STATUS`, `STALL`, `BUSY`, `FULL`, and `RESET` can affect polling and clear paths. Wrong masks can cause lost interrupts, stuck waits, missed cache flush completion, or accidental acknowledgements.
- Aperture/base/mask pairs and low/high register pairs must remain paired by register family and instance. Mixing MES, MEC, and GFX RS64 aperture fields would target different command processor address windows.
- Many fields include reserved or unused regions. This header names them but does not grant permission for arbitrary writes; consumers should preserve reserved bits unless hardware documentation says otherwise.
- Apparent repetition is intentional generated hardware surface. Manual cleanup, sorting, or sharing of definitions across instances would risk breaking token-pasted consumers and instance-specific programming.

## Unresolved Cross-Chunk References

- The start of `CP_ME_COHER_CNTL`, including its register comment and visible `__SHIFT` definitions for the masks at this chunk boundary, is before line 29651.
- The remainder of `GL2C_CTRL3`, including later shift definitions and all matching masks, continues after line 32360.
- Register offsets, base indices, reset values, access type metadata, and reserved-bit semantics are outside this shift/mask chunk.
- Valid enumerated values for fields such as primitive type, index type, GS output primitive type, SPI configuration selections, GDS atomic operation selection, RS64 control modes, cache sizing/rates, fill sizes, arbitration modes, and GL2C compression options are not documented in this header slice.
- Runtime sequencing for coherency operations, GDS atomics, RS64 boot/interrupt/cache control, SPI throttling, GL1/CH/GL2 reset/cache operations, and interrupt/status polling must be resolved from consuming AMDGPU code or hardware specifications.
