# Chunk Research: chunk_697950b48fd9_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 9807-12317

## Scope

This chunk is a generated-style AMD DCN 2.1 register shift/mask header slice. It contains preprocessor constants for bitfield extraction and construction; it does not contain C functions, data objects, structs, enums, or executable statements.

The visible range covers the tail of the `DC_PERFMON7_PERFCOUNTER_CNTL` register field masks, the remainder of the `DC_PERFMON7` performance monitor field definitions, full repeated register-field blocks for HUBP/HUBPREQ/HUBPRET/CURSOR instances 1 and 2, the `DC_PERFMON8` and `DC_PERFMON9` monitor blocks, the HUBP3 block, and most of the HUBPREQ3 block. The range ends inside `HUBPREQ3_CURSOR_SETTINGS`.

## APIs And Data Defined

The API surface is a set of `#define` macros named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These are intended to be consumed by register access helpers that shift values into hardware bit positions or mask values read from memory-mapped registers. In this line range there are 2,108 `#define` entries: 1,053 shift constants and 1,055 mask constants.

Major visible macro families:

- `DC_PERFMON7_*`, `DC_PERFMON8_*`, and `DC_PERFMON9_*`: performance counter control, counter state, perfmon control, counted-value interrupt/status, low/high counter value, read select, counter stop, counter offset, active, restart, and interrupt fields.
- `HUBP1_*`, `HUBP2_*`, and `HUBP3_*`: hub pipe surface format, tiling, address configuration, primary/secondary viewport start and dimensions, request-size configuration, hub pipe control, clock control, VM page config, debug DB, and measurement-window controls for `DCFCLK` and `DPPCLK`.
- `HUBPREQ1_*`, `HUBPREQ2_*`, and `HUBPREQ3_*`: request-side surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, flip control and flip interrupt fields, in-use and earliest-in-use addresses, expansion mode, TTU/QoS watermarks, VM system aperture and L1 TLB control, blanking, scaler destination timing, prefetch, vblank/flip/nominal request parameters, per-line delivery, cursor timing settings, pixel-frequency conversion, DRQ delta limit, and memory power control/status.
- `HUBPRET1_*` and `HUBPRET2_*`: return-side control, memory power control/status, read-line control/value/status, and interrupt fields.
- `CURSOR0_1_*` and `CURSOR0_2_*`: cursor control, surface address, size, position, hot spot, stereo control, destination offset, memory power, dynamic metadata address/control/QoS/status, and software metadata access fields.

The macros encode 32-bit register layouts with hexadecimal constants ending in `L`. Common patterns include full 32-bit address low masks such as `0xFFFFFFFFL`, high-address masks such as `0x0000FFFFL`, paired 14-bit viewport fields at bit 0 and bit 16, and high-bit selector fields such as `0xE0000000L`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping:

1. Each register comment names a hardware register.
2. One or more `__SHIFT` macros assign bit positions for that register's fields.
3. Matching `_MASK` macros provide the bit masks for the same fields.
4. `// addressBlock:` comments partition the generated definitions by DCN hardware sub-block instance.

Runtime control flow is introduced only by consumers outside this chunk. Typical users include AMDGPU DC register read/modify/write helpers that pair these masks and shifts with companion register address macros, then program display hub, cursor, memory-request, VM, flip, prefetch, QoS, and performance-monitor hardware state.

## State And Data Effects

This chunk has no storage duration objects and performs no mutation. Its indirect effect is compile-time: any included C source can use these constants to compose values written to memory-mapped display controller registers or to decode status bits read back from those registers.

Hardware state represented by the macros includes:

- Surface memory layout: pixel format, tiling mode, swizzle mode, bank/pipe/interleave parameters, meta-surface addresses, and luma/chroma primary/secondary addresses.
- Display fetch geometry: viewport starts/dimensions, scaler destination positions, pitch, prefetch ratios, vblank/flip/nominal PTE and metadata timing, and per-line delivery timing.
- VM and memory behavior: VMID, system aperture bounds, L1 TLB enable/access mode, unmapped access, advanced driver model enable, memory power force/disable/status fields for request and return paths.
- Synchronization and interrupts: flip immediate/grph-stereo/surface-flip fields, flip occurred/status/clear bits, HUBPRET interrupt mask/type/clear/status bits, perf counter interrupt status/ack bits.
- Instrumentation: perfmon counter state, run enable start/stop selectors, report count, count-off control, counter value low/high reads, and clock measurement windows.

Because these are preprocessor constants, incorrect values would not be detected locally; errors would surface as bad register programming, incorrect status decoding, or hardware feature misconfiguration at call sites.

## Dependencies

This chunk depends on the surrounding generated header context for include guards, naming conventions, and adjacent macro groups. It is not syntactically independent because both chunk boundaries split register groups.

Expected consumers depend on additional headers outside this range:

- Companion DCN register offset/address headers that define the actual register addresses for names such as `HUBP1_DCSURF_SURFACE_CONFIG` and `HUBPREQ2_DCN_VM_MX_L1_TLB_CNTL`.
- AMDGPU DC register helper macros/functions that combine `*_MASK` and `*__SHIFT` definitions during register reads and writes.
- Hardware programming code that knows the legal enumerated values for fields such as pixel format, tiling/swizzle mode, rotation, VM access mode, QoS level, flip mode, interrupt type, cursor mode, and perfmon selector fields.

The repeated instance naming is itself a dependency: instance-specific users must select matching `HUBP1`/`HUBPREQ1`/`HUBPRET1`/`CURSOR0_1` or `HUBP2`/`HUBPREQ2`/`HUBPRET2`/`CURSOR0_2` macro families rather than mixing fields from different hardware instances.

## Risks And Invariants

- The chunk begins in the middle of `DC_PERFMON7_PERFCOUNTER_CNTL`: the shifts and early masks for that register are before line 9807, while this chunk starts at `PERFCOUNTER_RESTART_EN_MASK`.
- The chunk ends in the middle of `HUBPREQ3_CURSOR_SETTINGS`: only three shift macros are visible through line 12317; `CURSOR1_CHUNK_HDL_ADJUST__SHIFT` and all corresponding masks continue after the chunk.
- Shift/mask pairing is the key invariant. For each complete field, the mask must align with the shift and field width. A mismatch will silently corrupt register packing or unpacking.
- These definitions are highly repetitive across instances. Copy/paste or generator errors that substitute the wrong instance prefix could compile cleanly while programming the wrong display pipe.
- Address and high-address fields are split across low/high registers. Consumers must preserve the expected low 32 bits plus high 16 bits convention and must handle chroma `_C` variants separately from luma fields.
- Several fields are write-one-to-clear or status/ack style by naming (`*_CLEAR`, `*_ACK`, `*_STATUS`, `*_OCCURRED`). Generic read-modify-write code must avoid accidentally acknowledging interrupts or clearing latched status.
- Power-control fields include force/disable/status controls for multiple memories. Incorrect programming can affect display fetch reliability or power behavior rather than producing a local compile-time failure.
- Since this file is generated hardware-description material, manual edits are risky unless regenerated and validated against the ASIC register specification.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON7_PERFCOUNTER_CNTL` register definition starts before line 9807.
- The rest of `HUBPREQ3_CURSOR_SETTINGS`, plus subsequent `HUBPREQ3_REF_FREQ_TO_PIX_FREQ`, `HUBPREQ3_DST_Y_DELTA_DRQ_LIMIT`, memory power, HUBPRET3, cursor, and later instance blocks continue after line 12317.
- Register address macros and the helper APIs that consume these shifts and masks are outside this chunk.
- Legal value enumerations for many selector fields are not visible here; this chunk only gives positions and masks.
- Hardware-level semantics such as reset values, read/write permissions, side effects, and timing constraints are not represented in this header slice.
