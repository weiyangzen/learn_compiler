# Chunk Research: chunk_4de4ad361533_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 29926-32535

## Scope And Role

This chunk is a generated AMDGPU GC 10.1.0 shader/header register field mask section. It defines C preprocessor constants for register bit shifts and masks; it contains no functions, structs, enums, inline helpers, or executable control flow.

The visible API is a macro namespace for GL2 load-balance and address steering controls, many GC performance counter data and selector registers, command processor latency/draw-window controls, shader/graphics block counter selectors, color/depth filter selectors, and the beginning of RLC streaming performance monitor ring/accumulator control.

The range starts at the tail of `GL2C_LB_DATA0` with only its `DATA_MASK` visible, continues through `gc_perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, `gc_gcatcl2perfddec`, and most of `gc_perfsdec`, and ends at `RLC_SPM_ACCUM_SAMPLES_REQUESTED__RESERVED_MASK`.

## APIs And Visible Entry Points

The exported names follow the generated convention:

- `REGISTER__FIELD__SHIFT`: field bit position inside a 32-bit register value.
- `REGISTER__FIELD_MASK`: mask for isolating or clearing that field.
- Register comment markers such as `//SQ_PERFCOUNTER0_SELECT` group the macros that immediately follow.
- Address block markers such as `// addressBlock: gc_perfddec` divide the generated register namespace by hardware decode block.

Major visible register families:

- GL2 load-balance and steering: `GL2C_LB_DATA1` through `GL2C_LB_DATA3`, `GL2C_LB_CTR_SEL0/1`, `GL2A_ADDR_MATCH_*`, `GL2A_PRIORITY_CTRL`, `GL2A_CTRL`, and `GL2_PIPE_STEER_0/1`.
- Performance counter readback data under `gc_perfddec`: low/high counter data for CPG, CPC, CPF, GRBM, per-SE GRBM, GE, PA_SU, PA_SC, SPI, SQ, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RLC, RMI, UTCL1, GCR, PA_PH, GL1A, CHA, and GUS. Most expose full-width `PERFCOUNTER_LO`, `PERFCOUNTER_HI`, or `DATA` fields.
- L2/VM performance counter data blocks: `GC_ATC_L2_PERFCOUNTER_*`, `GCMC_VM_L2_PERFCOUNTER_*`, `GCVML2_PERFCOUNTER2_*`, and `GC_ATC_L2_PERFCOUNTER2_*`.
- Performance selector/control registers under `gc_perfsdec`: CP/CPF/CPG/CPC selector and latency-stat controls, `CP_PERFMON_CNTL`, draw object/window registers, GRBM global and per-SE selectors, GE/PA/SPI/SQ/SX/GCEA/GDS/TA/TD/TCP/GL*/CH*/CB/DB selector registers, and RLC SPM controls.
- RLC streaming performance monitor and accumulator setup: `RLC_SPM_PERFMON_CNTL`, ring base/size/read/write pointers, segment sizing, mux-select address/data windows, skew/sample delay controls, accumulator data/control RAM access, accumulator status/control/mode, threshold, and requested sample count.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative hardware metadata.

The local structural flow is sequential:

1. Finish GL2C load-balance data and selector masks, then define GL2A address match, priority, control, and pipe steering fields.
2. Enter `gc_perfddec` and list readback registers for many graphics pipeline performance counters. These are mostly low/high 32-bit halves for 64-bit counter values or full-width data registers.
3. Define small dedicated L2/VM performance counter readback blocks for GC ATC L2, GCMC VM L2, and GCVML2.
4. Enter `gc_perfsdec` and define selector/control registers that choose which events feed the readback counters, including CP latency statistics and draw-window gating.
5. Define repeated selector layouts for graphics blocks. Many counters use pairs of event selectors (`PERF_SEL`, `PERF_SEL1`, or numbered variants), counter modes, performance modes, SPM modes, instance selectors, or pipe/filter selectors.
6. End in RLC SPM setup and accumulator control macros, which provide the register fields used by runtime code to configure streaming perfmon capture rings and accumulation sequences.

Downstream code is expected to pair these macros with companion register offset headers and AMDGPU register access helpers. Typical use is read/modify/write: clear a field with `_MASK`, shift a new value by `__SHIFT`, and write the composed register value.

## State And Data

All state represented here is hardware register state. The macros describe bit layout only; they do not hold state themselves.

Important state categories:

- GL2 load-balance state: four data words, two selector registers containing selector/divider fields, GL2A address match disable/mask/size, GL2A priority disable, a small GL2A arbitration/burst control, and pipe-to-channel steering maps for queues Q0 through Q3.
- Counter readback state: large groups of low/high counter halves for CP, GRBM, geometry, primitive assembly, shader processor, shader queue, shader export, cache, color/depth, RLC, RMI, translation cache, and related graphics blocks. A visible consumer must combine matching `_LO` and `_HI` fields for 64-bit counter values where hardware treats them as pairs.
- CP/perfmon control state: `CP_PERFMON_CNTL` carries normal perfmon state, SPM perfmon state, enable mode, and sample-enable fields. CP/CPF/CPG/CPC selectors choose event IDs and modes, while latency-stat selector registers carry index, clear, and enable bits.
- Draw-window state: `CP_DRAW_OBJECT`, `CP_DRAW_OBJECT_COUNTER`, `CP_DRAW_WINDOW_MASK_HI`, `CP_DRAW_WINDOW_HI`, `CP_DRAW_WINDOW_LO`, and `CP_DRAW_WINDOW_CNTL` encode object filtering and draw-window min/max/high/mode gating.
- GRBM busy/clean mask state: global `GRBM_PERFCOUNTER0/1_SELECT` fields include user-defined busy/clean mask bits for DB, CB, TA, SX, SPI, SC, PA, GRBM, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, and RMI. Per-SE selectors expose a related but not identical set, including UTCL1 and GL1CC, with additional high selector registers for UTCL1, GL2CC, SDMA, CH, PH, PMM, GUS, and GL1CC.
- Per-block selector state: GE, PA_SU, PA_SC, SPI, SQ, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, and DB selector registers define event IDs and collection modes. Some blocks use only one `PERF_SEL`, while others pack two or four event selectors across `SELECT` and `SELECT1` registers.
- Shader queue state: SQ exposes 16 performance counter selector registers, `SQC_BANK_MASK`, SPM mode, perf mode, shader-stage enable bits in `SQ_PERFCOUNTER_CTRL`, counter rate, disable-flush, and `SQ_PERFCOUNTER_CTRL2__FORCE_EN`.
- Filtering/binning state: `SPI_PERFCOUNTER_BINS` defines four min/max nibbles; `CB_PERFCOUNTER_FILTER` defines enable and selection fields for operation, format, clear, MRT, sample count, and fragment count filters.
- RLC SPM state: ring mode, sample interval, ring base low/high, ring size, segment sizing, ring read/write pointers, global/SE mux-select address/data windows, deserializer/sample/mux skew, indirect sample delay indexes/data, accumulator RAM windows, accumulator status flags, strobe controls, automatic mode bits, accumulation threshold, and requested sample count.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register include ecosystem:

- Companion GC 10.1.0 offset/address headers provide register addresses. This file provides only field positions and masks.
- Earlier and later sections of `gc_10_1_0_sh_mask.h` provide adjacent macros in the same namespace. This range starts and ends inside larger generated register families.
- Runtime AMDGPU code is expected to use these constants through register access helpers and perf counter programming paths; this chunk does not show those callers.
- The generated naming convention is part of the API. The exact spelling of prefixes such as `GL2C`, `GRBM_SE0`, `GCVML2`, `RLC_SPM`, field capitalization such as `data`, `addr`, `NumbSamplesCompleted`, and suffixes such as `PERF_MODE1` must be preserved for existing call sites.
- Hardware manuals or generated metadata are needed to map event selector numeric values to semantic events. This header exposes the bit locations for selectors but not the event catalog.

## Risks And Edge Cases

- The chunk starts at line 29926 with only `GL2C_LB_DATA0__DATA_MASK`; the matching comment and `DATA__SHIFT` are immediately before the requested range. A merged per-file report must avoid treating `GL2C_LB_DATA0` as mask-only.
- The chunk ends at `RLC_SPM_ACCUM_SAMPLES_REQUESTED`; later RLC SPM fields such as accumulator write count, SE/global segment-size variants, and virtualization controls begin after line 32535.
- Many selector blocks are highly repetitive but not identical. For example, CP/CPF/CPC/CPG selectors use 10-bit event selectors plus SPM/counter modes, SQ selectors use 9-bit `PERF_SEL` plus `SQC_BANK_MASK`, CB selectors use 9-bit masks, and DB selectors use 10-bit masks. Blindly sharing constants across blocks can compile while selecting the wrong event bits.
- Several selector registers pack multiple events into one 32-bit value. Updating one `PERF_SEL` field without preserving the other selector or mode fields can unintentionally reprogram another counter.
- `SELECT1` register naming is inconsistent by design: some blocks use `CNTR_MODE2/3`, some use `PERF_MODE2/3`, and some counters have no `SELECT1` at all. Caller code must use the exact register-specific macro set.
- GRBM global and per-SE busy-mask selectors have different bit positions and different component coverage. Copying global `GRBM_PERFCOUNTER*` masks into `GRBM_SE*` registers, or the reverse, would misconfigure user-defined busy masks.
- Fields named `RESERVED` are explicitly masked in the generated output. Read/modify/write paths should preserve reserved bits where hardware requires it and should avoid synthesizing arbitrary values for those fields.
- RLC SPM control includes strobe-style fields such as `StrobeStartAccumulation`, `StrobeResetAccum`, and `StrobeStartSpm`; these are likely edge/action controls rather than persistent configuration bits. Incorrect repeated writes could reset, start, or interrupt capture unexpectedly.
- RLC SPM ring programming spans base low/high, size, read/write pointer, segment size, sample interval, mux selectors, and accumulator mode/status. Partial updates can leave a capture ring inconsistent even though every individual mask is valid.
- Some full-width data fields use `0xFFFFFFFFL`; code that shifts values before masking must avoid undefined or implementation-sensitive behavior from signed `long` promotion on unusual C environments, although Linux build targets normally handle these generated constants as intended.

## Unresolved Cross-Chunk References

- Lines before 29926 are required for the complete `GL2C_LB_DATA0` definition and for `GL2C_LB_CTR_CTRL`, which controls the load-balance counter data registers seen at this chunk boundary.
- Earlier GL2C control registers, including `GL2C_CTRL3`, precede this range and provide context for the GL2C/GL2A controls continued here.
- Later lines after 32535 continue the RLC SPM register family with accumulator write count, revised SE/global segment sizing, virtualization control/status, and additional perfmon state.
- Register address macros and any MMIO programming sequences are not present in this shift/mask header. They must be resolved from companion generated GC 10.1.0 headers and AMDGPU perfmon/RLC driver code.
- Event selector values for `PERF_SEL*`, `PERF_MODE*`, `CNTR_MODE*`, `SPM_MODE`, and filter selector fields are not defined in this chunk; external event tables or hardware documentation are needed to interpret the numeric values.
