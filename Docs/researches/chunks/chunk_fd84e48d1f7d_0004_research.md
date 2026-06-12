# Chunk Research: chunk_fd84e48d1f7d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`
Line range: 7465-9919

## Scope Summary

This chunk is part of a generated AMD GC 11.0.0 register-offset header. It contains preprocessor constants only: symbolic register names mapped to numeric register offsets, plus companion `<register>_BASE_IDX` constants that select the MMIO base aperture used by AMDGPU register access helpers. There are no C functions, structs, enums, local variables, branches, or executable statements.

The requested range starts inside the `gc_cprs64dec` address block, immediately after `regCP_MES_SCRATCH_INDEX` at line 7464. Line 7465 is only that register's `regCP_MES_SCRATCH_INDEX_BASE_IDX`. The chunk then continues through the tail of CP/MES and CP/GFX RS64 offsets, several cache/shader/performance address blocks, AVFS blocks, CP hypervisor/microcode-address blocks, and the beginning of the RLC block.

Address blocks explicitly entered in this range:

- `gc_gl1dec`, base address `0x33400`.
- `gc_chdec`, base address `0x33600`.
- `gc_gl2dec`, base address `0x33800`.
- `gc_gl1hdec`, base address `0x33900`.
- `gc_perfddec`, base address `0x34000`.
- `gc_perfsdec`, base address `0x36000`.
- `gc_grtavfs_grtavfs_dec`, base address `0x3ac00`.
- `gc_grtavfs_se_grtavfs_dec`, base address `0x3ad00`.
- `gc_grtavfsdec`, base address `0x3ac00`.
- `gc_cphypdec`, base address `0x3e000`.
- `gc_rlcdec`, base address `0x3b000`.

The chunk exports 1,205 register-offset macros and 1,206 `_BASE_IDX` macros. The mismatch is expected for this chunk because the first line is the `_BASE_IDX` partner for a register whose offset macro is in the previous chunk.

## APIs And Data Surface

The API surface is entirely macro-based. Consumers include this header and refer to names such as `regCP_MES_*`, `regGL2C_*`, `regGRBM_*`, `regGRTAVFS_*`, or `regRLC_*` when issuing indexed register reads/writes through AMDGPU register accessor macros. Each normal register entry has the pattern:

- `#define regNAME 0x....`
- `#define regNAME_BASE_IDX <index>`

The offset value is a register-number style offset relative to the hardware block mapping scheme used by the AMD ASIC register infrastructure. The base-index value is `1` for all visible definitions in this chunk, including the CP/MES tail, cache/shader/performance blocks, AVFS blocks, CP hypervisor block, and RLC block. Earlier chunks in this file contain base index `0` for other address spaces, so consumers must not infer a single global base index for the whole header.

Major register families visible in the chunk:

- CP/MES control and machine-state registers: scratch, instruction pointer, machine status/cause/bad-address/IP, cycle/time/instret counters, ISA/vendor/arch/implementation/hart IDs, instruction/data-cache controls, timer compare, process quantum, doorbell controls, debug interrupt pointer, general-purpose registers, local aperture/base/mask registers, interrupt data, performance controls, and pending-interrupt state.
- CP/GFX RS64 and command-processor aperture/control registers: MEC/ME/PFP/CPC/CPF/CPG memory-base and aperture ranges, RS64 instruction/data cache base and bound registers, RS64 context/status/debug registers, trap/interrupt state, scalar register windows, and many `CP_GFX_RS64_DC_APERTURE*_{BASE,MASK,CNTL}{0,1}` triplets.
- GL1/GL1C/GL1I/UTCL1/GL1H/GL2C/GL2A cache and translation registers: DRAM burst mask, arbiter/status, GL1C UTCL0 control/status/retry, GL1A and GL1C performance counters, GL2 cache scrub/debug/test/bypass/cacheable-client controls, GL2C performance counters, GL2A debug and performance counters, GL2C/GL2A LBPM and counter selection.
- CH/CHA/CHC/CHCG/GCEA/GUS fabric/channel registers: status, clock-control and memory power controls, poison status/mask, clock-gating overrides, and channel/fabric performance counters.
- Shader and graphics front-end/per-pipe performance registers: GRBM, GE1, GE2, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, DB, CB, TCP, TA, TD, RMI, GDS, CPF, CPC, CPG, GCR, GUS, and GCEA performance-counter select, select1, lo, hi, control, status, and counter-identification registers.
- AVFS and voltage/frequency management registers: GRTAVFS control, force, fused target, droop, current, threshold, bypass, status, trap, power, debug, soft-reset, PSM, and clock-control registers, plus per-SE GRTAVFS mirrors and RTAVFS indirect address/write-data accessors.
- CP hypervisor and microcode-address aliases: PFP, ME, and MEC microcode address/data registers, instruction-cache base/control registers, MES instruction/data base and bound registers, and MEC data/instruction base/bound registers.
- RLC beginning: RLC control/status, timestamp and GPU/ref clock counters, GPM timer interrupts/control/status, legacy/normal interrupt state and clear registers, microcode control, GPM thread reset/priority/enable/cache-invalidate registers, RLCG doorbell controls/ranges/data windows, clock-gating and dynamic power-gating controls, WGP power-gating status, and the first SERDES read-index/data register pair.

Some offsets are intentionally shared by more than one macro name. Examples visible here include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO` at `0x5850`, and `regCP_MEC_DC_BASE_LO` and `regCP_MEC_MDBASE_LO` at `0x5870`. These aliases expose alternate hardware naming conventions for the same register offsets.

## Control Flow And Programming Model

There is no direct control flow in this header. The implied control flow is the register-access workflow used by AMDGPU:

1. ASIC-specific driver code includes this generated offset header, usually alongside matching shift/mask headers.
2. A driver path selects a hardware block or engine instance, chooses a symbolic `reg*` macro, and passes its offset plus base index to an MMIO or indexed-register accessor.
3. Companion shift/mask definitions, or block-specific helper code, determine which bits to program once the register address is selected.
4. Hardware consumes the register write or produces status/counter data for register reads.

The macro ordering follows generated hardware address order rather than software call order. Within repeated ranges, the pattern is regular: a register offset macro is followed immediately by its `_BASE_IDX` macro. Performance-counter families also follow predictable register layouts: select registers, select1/hi variants, low/high counter values, control/status registers, and optional ID/bins registers.

Several visible control domains are implied by names:

- CP/MES setup paths configure firmware processor state, local apertures, doorbells, interrupt data, and scratch/debug state.
- CP/GFX RS64 paths configure instruction/data memory apertures and context windows for graphics command processing.
- Performance monitoring paths program `*_PERFCOUNTER*_SELECT` registers, read `*_LO`/`*_HI` counter pairs, and use block-specific control/status registers.
- AVFS paths adjust or inspect clock/voltage control and droop/threshold state.
- RLC paths manage microcode, GPM threads, interrupts, doorbells, clock counters, clock gating, and power gating.

Because this header only names offsets, it does not encode access ordering constraints. Any required sequencing, polling, read-modify-write discipline, reset ordering, firmware loading order, or interrupt acknowledgment order is enforced by driver code and hardware documentation outside this chunk.

## State Represented

The macros identify hardware state rather than storing software state. State categories represented in this chunk include:

- Firmware-processor architectural state: MES scratch, instruction pointer, machine status, trap cause/address, interrupt-pending state, counters/timers, ISA/vendor/arch IDs, and generic-purpose registers.
- Firmware memory mapping: instruction-cache/data-cache bases, bounds, apertures, masks, local scratch/instruction apertures, RS64 DC apertures, and MEC/MES data/instruction base and bound pairs.
- Command-processor execution state: CP graphics RS64 context, status, debug, trap, interrupt, scalar register windows, PFP/ME/MEC microcode address/data access, and draw-window controls.
- Cache and fabric state: GL1/GL1C/GL2 controls/status, UTCL retry/status, cache scrub/debug/test/bypass state, channel/fabric poison and clock/power management state.
- Graphics pipeline instrumentation state: per-block performance counter selection, counter low/high values, control, status, and counter ID data for GRBM, GE, PA, SPI, PC, SQ/SQG, SX, DB, CB, TCP, TA, TD, RMI, GDS, CP subblocks, GCR, GUS, and GCEA.
- Adaptive voltage/frequency state: GRTAVFS enable/control, force values, fused target values, droop/current/threshold readings, bypass/debug/trap/power/status, PSM, soft reset, and SE-specific AVFS mirrors.
- RLC state: RLC control/status, timestamps and clock counters, GPM timers and thread controls, GPM DMA/cache-invalidate completion, interrupt status/clear, RLCG doorbell data, clock gating overrides, dynamic power-gating request/status, WGP power-gating masks, and SERDES readback index/data.

The header does not state which registers are read-only, write-only, read/write, write-one-clear, latch-on-read, or indirect-indexed. Names such as `*_STATUS`, `*_CLEAR`, `*_CNTL`, `*_ADDR`, `*_DATA`, `*_INDEX`, and `*_RD_DATA` provide clues but are not a substitute for the consuming driver logic or hardware specification.

## Dependencies

Direct dependencies are preprocessor-only:

- The include guard `_gc_11_0_0_OFFSET_HEADER` encloses this generated header.
- Consumers depend on macro names and numeric values exactly as generated. There are no included headers or local type dependencies in the visible range.
- The offsets are typically paired with generated shift/mask headers for GC 11.0.0, such as same-family `*_sh_mask.h` files, when callers need field-level packing.
- AMDGPU register accessor macros and helper functions outside this file interpret the `_BASE_IDX` constants and offset values. This chunk does not define those accessors.

Cross-file consumers are expected to include this file through AMD GPU register-definition plumbing rather than hand-maintaining address constants. The macro names are part of a generated contract: renaming or removing a macro breaks compile-time references in CP, MES, RLC, performance-monitoring, power-management, debug, and firmware-loading code that targets GC 11.0.0.

## Risks And Invariants

Key risks:

- Offset correctness is critical. A wrong numeric value can redirect an MMIO access to a different hardware register, causing firmware-load failures, hangs, incorrect performance data, broken power management, or lost interrupts.
- `_BASE_IDX` correctness is equally important. An otherwise correct offset with the wrong base index can address the wrong aperture.
- Aliased offsets must be preserved intentionally. Deduplicating `regCP_HYP_*` and non-HYP names, or `IC_BASE` and `MIBASE` aliases, could break source compatibility even though the numeric values match.
- The range starts and ends mid-address-block. A consumer treating this chunk as a complete block-level inventory would miss `regCP_MES_SCRATCH_INDEX` just before line 7465 and the continuation of RLC SERDES/RLC definitions after line 9919.
- Performance-counter families are highly repetitive. Mechanical edits risk off-by-one counter numbering, swapped `_LO`/`_HI` registers, or mismatched `SELECT`/`SELECT1` registers.
- Register names encode access semantics only informally. Code that writes status/clear/interrupt registers must use the correct hardware sequence from other sources; this header cannot prevent accidental clear or stale-status handling.
- The generated naming style includes historical or hardware-specific synonyms. Cosmetic cleanup would be unsafe unless all generated users and upstream register specs change together.

Useful invariants visible here:

- Every complete register entry inside the chunk has a following `_BASE_IDX` macro; the sole apparent orphan is the first line, which belongs to the previous line's register.
- All `_BASE_IDX` values in this range are `1`.
- Address-block comments give the hardware block and base address before newly-entered blocks.
- Register offsets generally increase within each generated block, with sparse gaps for undocumented, reserved, or separately generated registers.
- Many performance-counter groups use consistent select/value/control/status naming across hardware blocks, enabling table-driven driver code to share programming patterns.

## Unresolved Cross-Chunk References

- `regCP_MES_SCRATCH_INDEX` is defined at line 7464, just before this chunk; only its `_BASE_IDX` macro is in this report's range.
- The `gc_cprs64dec` address-block header and earlier CP/MES register definitions are in the previous chunk. This chunk only sees that block's tail.
- The RLC block starts here at line 9798 but continues after line 9919. Later RLC SERDES, power, debug, performance, and microcode-related offsets must be resolved in the next chunk.
- Field-level semantics are not available in this offset header. Bit shifts, masks, access widths, and enumerated values require companion generated shift/mask headers and hardware documentation.
- Runtime users are outside this chunk. The report identifies the offset API surface but does not prove which AMDGPU paths read or write each register.
- Address-block base comments alone do not describe how `_BASE_IDX` maps to physical MMIO bases. That mapping is provided by AMDGPU register-access infrastructure elsewhere in the driver.
