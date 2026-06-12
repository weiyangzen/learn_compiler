# Chunk Research: chunk_15a468d8eb3a_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 14843-17362

## Scope

This chunk is a middle slice of the AMDGPU GC 9.4.2 shader-mask header. It contains preprocessor constants for register field shifts and masks, not executable code. The requested range starts after the `WD_CNTL_STATUS` shift definitions and includes the corresponding masks, then covers graphics configuration, primitive assembly, scan converter, UTCL1, binner, performance counter data, and performance counter select registers. It ends after the `DB_PERFCOUNTER0_SELECT` shift definitions but before that register's mask definitions.

The slice contains 2,143 `#define` entries across 372 register-like groups. Of those, 1,072 are `__SHIFT` constants and 1,071 are `_MASK` constants. The off-by-one count is explained by the chunk boundaries: `WD_CNTL_STATUS` contributes only masks at the beginning, while `DB_PERFCOUNTER0_SELECT` contributes only shifts at the end.

## APIs And Data Defined

The exported interface is a large set of C preprocessor names following the generated AMD register header pattern:

- `REGISTER__FIELD__SHIFT` gives the field's least-significant bit position.
- `REGISTER__FIELD_MASK` gives the already-shifted bit mask used to isolate or construct that field.
- Register group comments, such as `//PA_SC_ENHANCE` and `//SQ_PERFCOUNTER_CTRL`, identify the register whose field constants follow.
- Address-block comments divide the chunk into `gc_perfddec` data-counter definitions at line 15457 and `gc_perfsdec` select/control definitions at line 16045.

The early graphics and pipeline groups include `CC_GC_PRIM_CONFIG`, `GC_USER_PRIM_CONFIG`, `WD_QOS`, `WD_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `VGT_*_MAX_WAVE_ID`, `GFX_PIPE_CONTROL`, shader-array inactive CU fields, `VGT_DMA_*`, `WD_BUF_RESOURCE_*`, and `PA_CL_*`/`PA_SU_*` status or enhancement registers.

The PA/SC section defines scan-converter and binner controls: FIFO depth and size fields, trap-screen write-lock bits, forced EOV counters, four `PA_SC_BINNER_EVENT_CNTL_*` registers, binner timeout and performance control registers, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, DSM control, tile steering override, sideband request delays, and PA UTCL1 control registers.

The `gc_perfddec` block provides low/high counter data masks for command processor, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI performance counters. These are mostly full-width masks such as `*_PERFCOUNTER*_LO__PERFCOUNTER_*_MASK` and `*_HI__PERFCOUNTER_*_MASK`, plus latency stats data fields.

The `gc_perfsdec` block provides performance counter selection and control fields. Common shapes include counter/event selectors (`PERF_SEL`, `CNTR_SEL0`, `CNTR_SEL1`, `CNTR_SEL2`, `CNTR_SEL3`), sampling or counter modes (`SPM_MODE`, `CNTR_MODE*`, `PERF_MODE*`), and block-specific filters. Examples include CP perfmon and draw-window registers, GRBM global and per-SE counter selection, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB select registers, `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`, `SPI_PERFCOUNTER_BINS`, `CB_PERFCOUNTER_FILTER`, and the start of `DB_PERFCOUNTER0_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion control is handled by the C preprocessor in consumers of this header. Driver code that includes this file can use the constants to build register values, extract register fields, program performance counter selectors, or test status bits.

The implicit data flow is mechanical:

1. A consumer chooses a register field macro pair.
2. Values are shifted by the `__SHIFT` amount and masked with the matching `_MASK`.
3. The resulting register word is read from or written to hardware through AMDGPU register access helpers defined elsewhere.

Because this file is only a generated constant map, all sequencing, register programming order, locking, firmware interaction, and validation live in other AMDGPU driver sources.

## State And Data Effects

The chunk itself mutates no C or driver state. Its effect is compile-time symbol definition. Once included, these macros influence hardware-visible state indirectly when other code writes GC 9.4.2 registers.

The constants describe several categories of hardware state:

- Primitive, wave, shader-array, and DMA configuration fields, including inactive IA/VGT/PA/CU masks and VGT DMA grouping or switching bits.
- UTCL1 status and control fields for WD, IA, and PA clients, including XNACK redo timer, VMID reset mode, drop/bypass/invalidate controls, and fault/retry/PRT status IDs.
- PA/SC rasterization and binning state, including clip/scissor behavior, EOV and streamout events, FIFO sizing, tile steering, DSM, sideband delays, and binner event/perf controls.
- Performance monitoring state across many graphics blocks, including counter data registers, event selectors, counter modes, shader/SE masks, SIMD/SQC filters, CB operation/format/MRT/sample filters, and SQ stage enable bits.

Correctness depends on each `__SHIFT` and `_MASK` matching the same field width and bit position. In this chunk, most fields are normal paired constants; boundary-split groups rely on adjacent chunks for the missing half.

## Dependencies

This header chunk depends on the surrounding generated AMD register-header ecosystem:

- Register address definitions for the same GC 9.4.2 registers are expected in related `*_offset.h` headers, not in this chunk.
- Consumers normally use helper macros or inline code from AMDGPU/DRM sources to apply masks and shifts when reading or writing registers.
- The semantic meaning of event selector values is not present here; these macros only provide bit positions and masks for selector fields.
- The file's include guards, generation provenance, and any earlier/later register groups are outside this range.

No C types, functions, structs, enums, or inline helpers are defined here. The only C language dependency is preprocessor macro expansion of integer literals with an `L` suffix.

## Risks And Edge Cases

- The range is not a syntactically complete logical section. It starts at `WD_CNTL_STATUS` masks after the shifts on lines 14839-14842 and ends before `DB_PERFCOUNTER0_SELECT` masks on lines 17363-17367.
- Manual edits are high risk because these constants mirror hardware register layouts. A single wrong bit position or mask can silently misprogram hardware or decode status incorrectly.
- Some names include doubled "mask" wording, such as fields named `*_MASK` producing macros like `SQ_PERFCOUNTER_MASK__SH0_MASK_MASK`. This is expected from the generator and should not be normalized by hand.
- Reserved and hardware-use-only fields are exposed alongside ordinary fields. Driver code must preserve reserved bits according to the register programming rules, which are not included in this header slice.
- The performance counter blocks repeat similar field layouts with small width differences. For example CB select fields use `0x000001FFL`/`0x0007FC00L` selector masks, while many TCP/TCC/TCA/GDS-style counters use 10-bit selector masks. Copying a pattern between blocks without checking the generated constants can introduce subtle counter programming bugs.
- Boundary-spanning register groups can confuse automated analysis that expects every comment group to have balanced shift/mask pairs inside a single chunk.

## Unresolved Cross-Chunk References

- The `WD_CNTL_STATUS` group begins before this chunk with `WD_BUSY`, `WD_SPL_DMA_BUSY`, `WD_SPL_DI_BUSY`, and `WD_ADC_BUSY` shift definitions.
- The `DB_PERFCOUNTER0_SELECT` group continues after this chunk with its `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` mask definitions, followed by additional DB performance counter select groups.
- Include guards, file-level comments, generation metadata, and any top-level conditional structure are outside this range.
- Register offsets and address-space definitions for these mask names are not visible here and must be read from the matching GC 9.4.2 offset headers.
- Actual users of these macros, including AMDGPU performance counter setup, register read/write paths, and any SOC-specific workarounds, are outside this header chunk.
