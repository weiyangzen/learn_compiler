# Chunk Research: chunk_279aa576dbb0_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 35102-37555

## Scope

This chunk is a generated AMD GC 12.0.0 register shift/mask header segment. It contains only C preprocessor constants and register/address-block comments: no functions, structs, enums, global storage, inline helpers, direct MMIO, or executable control flow.

The range contains 2,154 `#define` lines and covers two visible register address blocks:

- The tail of a performance-counter area before `gc_gfx_se_gfx_se_perfsdec`, starting at `TCP_PERFCOUNTER3_HI` and continuing through low/high counter-value registers for TCP, GL1C, GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA.
- `gc_gfx_se_gfx_se_perfsdec`, which defines selection, mode, filter, control, sample-finish, and thread-trace register fields for graphics/shader performance monitoring.
- `gc_gfx_se_gfx_se_pwrdec`, which defines clock-gating, soft-stall, force-clock, and override fields for SPI, PC, BCI, VGT, GS/NGG, PA, SQG, SQ, SP, and the beginning of SX clock-control registers.

The chunk starts on a complete register comment for `TCP_PERFCOUNTER3_HI`, but the matching TCP counter low registers and earlier TCP counter instances are in the previous chunk. It ends mid-register inside `GFX_ICG_SX_CLK_CTRL1`, before that register's remaining masks.

## APIs And Macro Surface

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching GC 12.0.0 offset/address macros and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, `RREG32`, and `WREG32`-style accessors elsewhere in the driver. This header is included by GC 12 users such as `gfx_v12_0.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code.

Visible macro groups include:

- Counter value windows: `*_PERFCOUNTER[0-7]_{LO,HI}` style definitions for TCP, GL1C, GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA. These expose full-width `PERFCOUNTER_LO` or `PERFCOUNTER_HI` fields.
- TCP filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN` fields for buffer, flat/dim, data and numeric formats, compression enable, shader-write mode, sample count, opcode type, temporal locality, scope, and request mode filtering.
- Perfmon state controls: `GRBMH_CP_PERFMON_CNTL` and `CP_PERFMON_CNTL_1` fields for perfmon state, SPM perfmon state, enable mode, and sample enable.
- Perf counter selectors: repeated `*_PERFCOUNTER<n>_SELECT` and `*_SELECT1` definitions for GE2_SE, GRBMH, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, TA, TD, TCP, GL1C/GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA. Common fields select event IDs (`PERF_SEL`, `PERF_SEL0..3`), counter modes (`CNTR_MODE`), streaming/perf modes (`SPM_MODE`, `PERF_MODE*`), and in larger GRBMH selectors the per-SIMD/SA/SE enable masks.
- Perf counter controls: `SQG_PERFCOUNTER_CTRL`, `SQG_PERFCOUNTER_CTRL2`, `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_CTRL2`, `SQG_PERF_SAMPLE_FINISH`, `RMI_PERF_COUNTER_CNTL`, `SPI_PERFCOUNTER_BINS`, and `CB_PERFCOUNTER_FILTER`. These fields gate shader-stage counting, disable ME pipe sources, force or VMID-filter counters, expose sample-finish status, filter CB operations/formats/MRTs/sample counts/fragments, and scope RMI counters by transaction/event/TC/CID/VMID/burst threshold.
- SQ thread trace: `SQ_THREAD_TRACE_BUF0/BUF1_{SIZE,BASE_LO,BASE_HI}`, `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `HALT`, `POWEROFF_RESTORE_1`, `STATUS`, `STATUS2`, draw/marker/dropped counters, and `FINISH_DONE_DEBUG`. These macros define buffer placement, mode, interrupts, double buffering, high/low-water behavior, SPI/SQ stalls, wave-start filtering, token inclusion/exclusion, write pointer buffer ID, halt/poweroff handshakes, owner VMID, busy/error/full/lost-packet status, and debug counters.
- Power and clock gating: `GFX_ICG_SPI_*`, `CGTX_SPI_DEBUG_CLK_CTRL`, `GFX_ICG_PC_CLK_CTRL`, `GFX_ICG_BCI_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_GS_NGG_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_CLK_CTRL`, `ICG_SQ_CLK_CTRL`, `ICG_SP_CLK_CTRL`, `GFX_ICG_SX_CLK_CTRL0`, and the partial `GFX_ICG_SX_CLK_CTRL1`. These fields expose on/off delays, hysteresis, soft-stall overrides, per-subblock force-clock enables, fine-grained clock-gating overrides, wave-clock overrides, per-WGP force-on masks, debug enables, and reserved high/low regions.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by external code that token-pastes or directly references these macro names, combines values with shifts and masks, and performs MMIO reads/writes against the corresponding GC 12.0.0 registers.

The field organization implies several hardware programming flows:

- Perfmon setup flow: select events and modes with `*_PERFCOUNTER*_SELECT*`, configure global perfmon state through CP/GRBMH control fields, optionally enable SPM or VMID-scoped collection, then read low/high counter-value registers.
- Counter filtering flow: narrow TCP, CB, and RMI events by request mode, buffer/data/format/opcode attributes, render-target/sample/fragment attributes, CID/VMID, transaction class, event windows, or burst-length threshold.
- SQ/SQG sampling flow: enable shader-stage counters, disable selected ME pipe sources, optionally force or VMID-filter counting, and observe `SQG_PERF_SAMPLE_FINISH__STATUS`.
- SQ thread-trace flow: program buffer base/size pairs, configure trace mode and token masks, enable interrupts or stalls, poll/write the trace write pointer, request halt/poweroff transitions, and inspect finish, busy, error, owner-VMID, buffer-full, packet-loss, and debug counter fields.
- Clock-control flow: write CGTT/ICG/FGCG override registers to force clocks on, bypass clock-gating logic, tune on/off delays and hysteresis, override stalls, or keep selected shader, SPI, VGT, PA, PC, BCI, SQ, SQG, SP, SX, ALU, TEX, and LDS subblocks active during bring-up, debug, profiling, or power-management workarounds.

Ordering constraints, polling timeouts, write-one-to-clear behavior, self-clearing bits, and legal field encodings are not represented here.

## State Represented

The file defines immutable compile-time constants, but the constants describe these runtime hardware states:

- Performance data state: low/high 32-bit counter values for multiple graphics blocks and up to eight PA_PH counters.
- Selection/configuration state: event select fields, counter modes, perf/SPM modes, sample enable, perfmon state, forced enable, VMID enable mask, shader-stage enables, disabled ME pipe sources, and per-SIMD/SA/SE counter enable masks.
- Filter state: TCP memory/request characteristics, CB operation/format/clear/MRT/sample/fragment filters, and RMI transaction/event/TC/CID/VMID/window/burst-threshold selection.
- Trace state: trace buffer addresses and sizes, trace mode, interrupt/double-buffer/high-water controls, stall controls, wave-start and token masks, write pointer offset and buffer ID, halt/poweroff readiness, owner VMID, finish/error/busy/full/lost-packet flags, and trace marker/draw/drop counters.
- Clock/power-management state: CGTT/ICG on-delay and off-hysteresis fields, soft-stall override bits, force-clock enable bits, performance/register/core/debug override bits, per-WGP force-on masks for shader subunits, and reserved fields that must be preserved or avoided by consumers.

## Dependencies

- Depends on the matching GC 12.0.0 register offset/address headers, especially sibling `gc_12_0_0_offset.h` style generated files, to supply actual MMIO register addresses and base indices.
- Depends on AMDGPU/KFD register helper conventions that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to exist exactly as generated.
- Depends on GC 12.0.0 hardware documentation or generator input for field meanings, legal values, access width, reset values, read/write permissions, and side effects.
- Depends on adjacent chunks for complete boundary context: this range does not include the earlier TCP counter set-up registers before `TCP_PERFCOUNTER3_HI`, and it does not finish `GFX_ICG_SX_CLK_CTRL1`.
- Runtime interpretation depends on GC, MES, KFD, GFXHUB, SDMA, profiling, debug, and power-management code outside this header. The header alone does not reveal which fields are used for normal operation versus diagnostics or workaround tables.

## Risks

- Generated mask constants such as `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on consumers doing unsigned-width register operations. Ad hoc signed arithmetic or narrower temporary types can mis-handle high-bit and full-width fields.
- Many selector registers are mechanically repeated with similar but not identical field sets. For example, some counters have full `PERF_SEL0..3`/`PERF_MODE0..3` or `CNTR_MODE` fields while others expose only `PERF_SEL` and `PERF_MODE`. Generic code must not assume every block has the richer layout.
- Names ending in `_MASK_MASK` can arise when the hardware field itself is named `*_MASK`, especially in clock-control or thread-trace fields. Consumers must distinguish generated suffixes from semantic mask fields.
- The header exposes debug, trace, clock-force, and soft-stall override controls with the same macro strength as ordinary perf counter selectors. Incorrect writes can perturb power management, clock gating, profiling, or shader execution without producing compile-time failures.
- Reserved fields are explicitly named in several clock-control registers. Full-register writes that do not preserve reserved bits risk hardware-specific side effects.
- This chunk cannot distinguish read-only status fields from writeable controls, write-one-to-clear bits, sticky error flags, or self-clearing commands. Fields such as `STATUS`, `FINISH_DONE`, `WRITE_ERROR`, `BUSY`, `HALT`, `POWEROFF_READY`, `SOFT_RESET`, and override bits require consumer-side semantics.
- Thread-trace buffer base high fields expose only low 13 bits while base low fields are full-width; callers must apply the matching address alignment and address-size rules from hardware documentation, not just the masks in this header.
- Clock-gating override registers may interact with firmware, golden settings, runtime power management, and profiling. Static analysis of this header cannot prove safe sequencing.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the full TCP perf-counter value block, including `TCP_PERFCOUNTER0_LO` through `TCP_PERFCOUNTER3_LO` and any surrounding address-block context before line 35102.
- Previous chunk: needed to determine whether preceding TD/TCP perf-counter controls share filters or counter sequencing with the `TCP_PERFCOUNTER_FILTER*` fields visible here.
- Next chunk: needed to complete `GFX_ICG_SX_CLK_CTRL1`; lines after 37555 contain at least the remaining `DBG_EN`, `RESERVED1`, `SX_SX_IO_SOFT_OVERRIDE`, and `BDS_SOFT_OVERRIDE` masks.
- Next chunk: needed for subsequent SX clock-control registers, beginning with `GFX_ICG_SX_CLK_CTRL2`, and for the rest of the `gc_gfx_se_gfx_se_pwrdec` clock-control area.
- External consumers: needed to resolve legal event IDs for each `PERF_SEL*` field, valid `PERF_MODE`/`SPM_MODE` encodings, RMI/CB/TCP filter value semantics, thread-trace ownership and buffer lifecycle, and clock-gating override sequencing.
