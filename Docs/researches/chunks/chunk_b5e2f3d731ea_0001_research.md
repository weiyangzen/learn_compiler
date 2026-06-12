# Chunk Research: chunk_b5e2f3d731ea_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 1-2695

## Scope

This chunk is the opening 2,695 lines of the AMD DCN 3.0.1 register offset header. It starts with the AMD MIT-style license and the `_dcn_3_0_1_OFFSET_HEADER` include guard, then defines a generated macro map from DCN register names to numeric register offsets plus companion `_BASE_IDX` macros.

The range is entirely preprocessor data. It contains no C functions, structs, variables, executable statements, or inline helpers. There are 1,188 visible register offset macros of the form `mm<REGISTER>` and 1,188 companion `mm<REGISTER>_BASE_IDX` macros; the remaining `#define` in the range is the include guard symbol.

The visible register blocks cover early DCN display, audio, memory hub, hubbub, VM, HUBP, cursor, and perfmon regions. The requested range ends in the middle of the `dce_dc_dcbubp2_dispdec_hubp_dispdec` address block, after `mmHUBP2_DCSURF_SEC_VIEWPORT_DIMENSION_C_BASE_IDX`.

## APIs And Data Defined

The API surface is a macro namespace consumed by AMDGPU display and DMUB code:

- Include guard: `_dcn_3_0_1_OFFSET_HEADER`.
- Register offset macros: `#define mmNAME 0xNNNN`, where the value is the register's generated offset within the appropriate MMIO/address space.
- Base index macros: `#define mmNAME_BASE_IDX N`, where `N` selects the register base segment used by AMD register-access helpers.
- Address-block comments that group the macros by hardware block and sometimes annotate a block base address, such as `dce_dc_dccg_dccg_dispdec` or `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`.

Major register groups visible in this chunk include:

- VGA and legacy indexed VGA-style registers, including `VGA_MEM_*`, `CRTC8_*`, `SEQ8_*`, `DAC_*`, `VGA_RENDER_CONTROL`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, and VGA source/cache/status controls.
- HDA/Azalia controller, stream, endpoint, input endpoint, root, CRC, DTO, DMA, and codec parameter registers.
- DCCG display clock generator registers for pixel clock resync, DTOs, refclk/dispclk/symclk controls, soft reset, audio DTOs, vsync latches, and clock gating.
- DC perfmon blocks `DC_PERFMON0` through `DC_PERFMON7` as they appear for DCCG, DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP instances.
- DMU, DMCU, IHC, RBBMIF, and DMCUB registers for power domains, firmware/RAM access, mailbox/outbox, scratch, interrupts, timers, fault addresses, and memory power.
- MCIF writeback and MMHUBBUB registers for writeback buffers, arbitration, warmup, VGA source split, memory power, soft reset, and VMID control.
- DCHUBBUB registers for SDPIF, return path, arbitration, watermarks, global timer, VM contexts, page-table base/start/end addresses, fault status, and host VM control.
- HUBP/HUBPREQ/HUBPRET/CURSOR instance 0 and instance 1 register sets, plus the beginning of instance 2 `HUBP2_DCSURF_*` viewport/surface configuration macros.

The macros are raw constants, not typed APIs. Callers combine them with generated shift/mask headers and SOC15-style register helpers to read or write actual hardware registers.

## Control Flow

There is no runtime control flow in this range. The only compile-time control flow is the include guard:

- If `_dcn_3_0_1_OFFSET_HEADER` is not already defined, this chunk defines it and exposes the offset macros.
- The closing `#endif` is outside the requested range because the full header continues to line 13,271.

Runtime behavior emerges only in consumers that pass these macros to register-access helpers. Typical control flow is: ASIC-specific code includes this offset header, includes the matching shift/mask header, selects a register macro for the current hardware generation, and then invokes read/write/update macros that use both the offset and `_BASE_IDX` values to address MMIO registers.

## State And Data Effects

This chunk does not allocate storage or mutate state. Its state model is compile-time register metadata:

- Each `mm...` macro gives the numeric address offset used for hardware access.
- Each `_BASE_IDX` macro selects one of the generated register base arrays or base-address classes used by AMDGPU/DC register access code.
- Several macros intentionally share the same numeric offset when hardware aliases multiple names onto one indexed or multifunction register, such as the legacy VGA and HDA immediate-command names.
- Repeated block families encode instance state by suffix, for example stream indexes `AZF0STREAM0` through `AZF0STREAM15`, VM contexts `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`, and HUBP/HUBPREQ/HUBPRET instance prefixes `HUBP0`, `HUBP1`, and the start of `HUBP2`.

Although the header itself is inert, incorrect values can directly alter driver state at runtime by causing reads or writes to hit the wrong display register. A wrong offset or base index can affect clocks, interrupts, VM page tables, DMCUB communication, framebuffer addresses, cursor configuration, watermarks, power gating, or perf counters.

## Dependencies

Direct dependencies in this chunk are minimal:

- The C preprocessor and integer constant expressions.
- No local include statements appear in the requested range.
- No C type names, function declarations, or external symbols are referenced.

Practical dependencies are outside the chunk:

- The matching `dcn_3_0_1_sh_mask.h` header supplies field masks and shifts for many of the same register names.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header for DCN 3.0.1 DMUB register programming.
- AMD register-access helpers such as SOC15/DC read-write macros depend on the offset and `_BASE_IDX` convention, even though those helpers are not defined here.
- Neighboring generated offset headers for other DCN revisions, such as `dcn_3_0_0_offset.h`, `dcn_3_0_2_offset.h`, and `dcn_3_0_3_offset.h`, provide similar names with generation-specific offsets and availability.

## Risks And Invariants

The main invariant is that every offset/base-index pair must match the DCN 3.0.1 hardware register map. This file is generated-style register metadata; manual edits are high risk unless they come from the same hardware-register source used to generate the sibling mask/shift header.

The `_BASE_IDX` values are as important as the offsets. A correct-looking `mm...` numeric value paired with the wrong base index can address the wrong MMIO aperture in callers that use base-indexed access helpers.

Alias definitions are expected and must not be deduplicated mechanically. Some registers share one offset because the hardware exposes indexed data, read/write aliases, or different semantic names for overlapping locations.

The repeated instance blocks must preserve naming and stride relationships. HUBP/HUBPREQ/HUBPRET instance 0 and instance 1 are visible, and instance 2 begins at the chunk boundary. Consumers commonly rely on instance-specific macro names rather than computing all offsets dynamically.

There is no type checking or bounds checking. A consumer can compile while using a DCN 3.0.1 macro on the wrong ASIC generation, with the wrong shift/mask header, or in the wrong block context.

The requested chunk is not a standalone header: the include guard does not close here, and the final address block is incomplete. Automated parsers should treat line 2695 as a chunk boundary, not as a semantic end of the `HUBP2` block.

## Unresolved Cross-Chunk References

- The remainder of `dce_dc_dcbubp2_dispdec_hubp_dispdec` starts at line 2696 with additional `HUBP2` request-size, control, clock, VMPG, and debug registers.
- Later chunks define the rest of HUBP/HUBPREQ/HUBPRET/CURSOR instances and many additional DCN blocks not visible here.
- The closing `#endif` for `_dcn_3_0_1_OFFSET_HEADER` is far after this chunk.
- Field-level semantics are not present in this offset header; they are resolved through `dcn_3_0_1_sh_mask.h` and hardware documentation.
- Actual read/write ordering, locking, polling, interrupt handling, and DMCUB mailbox protocols are implemented in consumer source files, not in this macro-only range.
- The generator or authoritative register database used to produce these constants is not visible in this chunk, so the source of truth for validating offsets remains external.
