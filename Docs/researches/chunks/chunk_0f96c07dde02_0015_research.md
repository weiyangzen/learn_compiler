# Chunk Research: chunk_0f96c07dde02_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 34998-37642

## Scope

This chunk is a generated AMD GC 12.1.0 shader/register shift-mask header segment. It contains only C preprocessor `#define` constants and register-boundary comments; it defines no executable code, functions, structs, enums, or storage.

The range starts near the beginning of the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` address block, immediately after the `WGS_COMPUTE_DISPATCH_INITIATOR` comment and after the first few shift definitions from that register. It continues through:

- WGS compute dispatch setup and shader program resource fields.
- WGS control, firmware/RS64, interrupt, context-save, local aperture, scratch, metadata, latency, and status fields.
- GL1/GL1X/GL1C/GL1XC arbitration, DRAM burst, credit, cache/UTCL, compression, and status fields.
- SE CAC and DIDT/EDC control, throttle, threshold, power-delta, and weight fields.
- Performance counter data registers for GE2, GRBMH, PA, SPI, PC, SQ, SQG, SX, TA, TD, TCP, GL1, CB, DB, RMI, UTCL1, and WGS blocks.
- Beginning of performance counter select registers, ending inside `PA_SU_PERFCOUNTER2_SELECT`.

The chunk has 2,118 `#define` lines in this range: 1,057 `__SHIFT` macros and 1,121 `_MASK` macros.

## APIs And Macro Surface

The public surface is macro-only. Most register fields appear as generated pairs:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed by AMDGPU register access helpers and generated tables to pack, update, or extract MMIO bitfields. The matching register addresses are not in this file; they are expected from sibling generated GC 12.1.0 address/offset headers.

Major visible macro groups:

- `WGS_COMPUTE_*`: compute dispatch dimensions, starts, thread counts, program address, dispatch packet/scratch address, program resources, VMID, resource limits, per-SE CU/thread-management masks, temporary ring size, restart coordinates, thread trace enablement, dispatch IDs, request control, DDID index, checksum, interleave, relaunch, wave restore address, prescaled dimensions, user SGPR data registers, dispatch tunnel/end/nowhere control.
- `WGS_*` control block fields: clock-gating sync, interrupt context/status, error/endian controls, generated base addresses, ME1 microcode address/data/checksum, suspend/context-save base/control/size fields, DDID base/control, RS64 program counter/vector/control/interrupt/pending/exception fields, local instruction/data/scratch apertures, data-cache/instruction-cache base/bounds/control fields, pipe priority, wait timers, firmware version, busy/stalled/status fields, scratch index/data, latency-stat select/data, timer/message, metadata base/control, and thread control.
- `GL1*` control fields: `GL1_ARB_CTRL`, `GL1X_ARB_CTRL`, DRAM burst mask/control, arbiter status, GL1A/GL1XA credits and client-free delays, GL1/GL1X fine-grain clock-gating override, GL1XA compression/override fields, GL1C/GL1XC control/status, UTCL0 control/status/retry, and GL1C/GL1XC secondary control fields.
- `SE_CAC_*` and `DIDT_*`: shader-engine current/activity counter controls, override values, window accumulation and clock-cycle fields, DIDT EDC throttle thresholds, stall patterns, status/overflow, rolling and average power deltas, stall performance counters, and per-client CAC weights for LDS/TCP/SQ/SP/SQC/CU/UTCL1/GL1C/SPI.
- `*_PERFCOUNTER*_LO/HI`: low/high counter data fields for geometry/SE, GRBMH, PA SU/SC/PH, SPI, PC, SQ/SQG, SX, TA, TD, TCP, GL1C/GL1XC/GL1A/GL1XA, CB, DB, RMI, UTCL1, and WGS performance counters. Most are full-width 32-bit data masks.
- `TCP_PERFCOUNTER_FILTER*` and `TCP_PERFCOUNTER_SET_DEFINE`: TCP perf counter filtering and select-set definition fields.
- `*_PERFCOUNTER*_SELECT` and `*_SELECT1`: beginning of event-select programming fields. The visible select registers encode event selectors (`PERF_SEL*`), counter modes (`CNTR_MODE`), and per-event perf modes (`PERF_MODE*`). The range covers GE2 select registers 0-3, GRBMH select 0-1, PA_SU select 0-1, and starts PA_SU select 2.

## Control Flow

There is no runtime control flow in this chunk. The effective behavior is indirect and occurs in code that includes this header and uses the constants for MMIO register programming.

The field names imply several hardware programming flows:

- Compute dispatch setup: consumers program program-address, dispatch-packet, scratch, dimensions, starts, thread counts, resource limits, user data, and `WGS_COMPUTE_DISPATCH_INITIATOR` bits before launching WGS compute work.
- Relaunch/restart handling: restart coordinates, wave restore addresses, relaunch controls, dispatch tunnel/end, and dispatch IDs are likely used by queue recovery, preemption restore, or hardware scheduling paths.
- WGS firmware/control flow: RS64 control, program counter, interrupt, timer, local aperture, context-save, and scratch-index/data registers expose a microcontroller-style programming/debug interface.
- Cache/interconnect setup: GL1/GL1X arbitration, burst, status, credits, compression, and GL1C/GL1XC/UTCL fields tune or report shader-engine cache/interconnect behavior.
- Power/thermal/activity handling: CAC and DIDT EDC fields configure measurement windows, throttle thresholds, stall patterns, activity weights, and power-delta reporting.
- Performance monitoring: counter select registers choose events/modes, while LO/HI registers expose sampled counter values; filter registers narrow TCP counter attribution.

## State Represented

This chunk represents hardware state as bit positions and masks:

- Dispatch state: launch enable, partial TG, order/append modes, cache invalidate controls, ping-pong/tunnel/restore flags, wave32/AMP shader controls, thread dimensions, TG/thread counts, CU destinations, per-SE static thread masks, start/restart/prescaled dimensions, and user data payloads.
- Shader program resources: VGPR/SGPR counts, priority, float mode, privilege/debug/perf disable bits, LDS size, exception enables, TGID/TID controls, dynamic VGPR, WGP mode/takeover, forward progress, image-op, workgroup-round-robin, and scratch enablement.
- Addressing and aperture state: program, dispatch packet, scratch, restore, context-save, generated base, DDID base, IC/DC base/bounds, local data/instruction/scratch aperture base/mask fields, and metadata base/control.
- Interrupt and firmware state: interrupt context IDs, interrupt status/free-count, WGS error, RS64 interrupt/pending/exception, microcode load/checksum/version, timers, machine/vector registers, and scratch data.
- Cache and arbitration state: GL1/GL1X arbitration weights/status, DRAM burst limits, credit pools, client free delays, GL1C/GL1XC state, UTCL retry/status, and compression override controls.
- Activity, power, and throttling state: CAC soft/override/window fields, DIDT EDC throttle/threshold/stretch/counter/stall fields, rolling/average power delta, and per-block activity weights.
- Performance state: event selectors and modes, full-width counter data registers, filter enables, and TCP/GL1/PA/SQ/SPI/CB/DB/RMI/UTCL/WGS performance samples.

## Dependencies

The chunk depends on the broader generated AMDGPU register ecosystem:

- Matching GC 12.1.0 register address/offset definitions for these same register names.
- Register access helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Hardware-specific consumers in AMDGPU GC/KFD/PM/perf/debug paths that understand access permissions, sequencing, reset values, and read-clear/write-one-to-clear semantics.
- Adjacent generated chunks for complete register definitions where this chunk starts or ends mid-register.

There are no C include dependencies visible within this range because the file segment is pure macro data.

## Risks

- The range starts after the `WGS_COMPUTE_DISPATCH_INITIATOR` comment and misses its first shift definitions (`COMPUTE_SHADER_EN` through `SCALAR_L1_INV_VOL`). The visible range still contains later shifts and all visible masks, so the register definition is split across chunks.
- The range ends in the middle of `PA_SU_PERFCOUNTER2_SELECT`; the visible portion contains its shifts and masks but not the following `PA_SU_PERFCOUNTER2_SELECT1` and later select registers.
- Generated shift/mask headers compile even if a field value is wrong. Consumers would only fail at runtime through incorrect hardware programming, invalid counter readings, or unstable dispatch/cache/power behavior.
- Many fields represent status, pending, interrupt, or error bits. This header does not encode whether they are read-only, write-one-to-clear, self-clearing, sticky, privilege-gated, or safe to modify during active workloads.
- Address and instance pairing is external. A correct mask used with the wrong offset, SE/XCC instance, or address block can silently target unrelated hardware state.
- Several register families are mechanically repeated (`*_PERFCOUNTER*`, `SE_CAC_WEIGHT_*`, `WGS_GP*`, `WGS_DATA*`, per-SE static thread management). Repetition increases the chance of generator or merge mistakes that are visually hard to spot.
- Some hardware control fields are high impact: dispatch initiator, program resource, cache arbitration, compression override, CAC/DIDT throttling, and firmware/RS64 controls can affect correctness, performance, or hangs if programmed out of sequence.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the full beginning of `WGS_COMPUTE_DISPATCH_INITIATOR`, including the register comment and initial shift definitions before line 34998.
- Previous chunk: needed to understand the preceding `SPI_TCP_CNTL` block that ends immediately before this WGS compute address block.
- Next chunk: needed to complete the PA_SU performance select family after `PA_SU_PERFCOUNTER2_SELECT`, including `PA_SU_PERFCOUNTER2_SELECT1`, PA_SU counter 3 select registers, and likely later PA/other performance selector definitions.
- External address headers: needed to map these shift/mask macros to concrete MMIO addresses and instance scopes for `CHIP_XCD_gfxip_xcc_gfx_se_*` address blocks.
- External driver consumers: needed to determine exact semantics for WGS dispatch/relaunch/tunnel controls, RS64 firmware registers, interrupt clearing, CAC/DIDT throttle programming, and performance counter sampling/filtering.
