# Chunk Research: chunk_e7427da5e313_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 51972-54450

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains no executable C functions, types, storage, or inline helpers; its API surface is a large set of preprocessor constants that describe bit positions and masks for display hardware registers.

The chunk starts inside the tail of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`, providing remaining acknowledge masks and the high counter-value mask, then completes `DC_PERFMON22_PERFMON_CVALUE_LOW`, `DC_PERFMON22_PERFMON_HI`, and `DC_PERFMON22_PERFMON_LOW`. It then covers repeated DSC encoder instances 2 through 5, matching DC perfmon instances 23 through 26, and the beginning of the DMCUB display microcontroller register block through `DMCUB_EXT_INTERRUPT_ACK`.

Major address blocks visible in this range:

- `dce_dc_dsc2_dispdec_dsc_top_dispdec`, `dce_dc_dsc3_dispdec_dsc_top_dispdec`, `dce_dc_dsc4_dispdec_dsc_top_dispdec`, and `dce_dc_dsc5_dispdec_dsc_top_dispdec`: DSC top-level clock and debug controls for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dsccif_dispdec`: DSC compressed-stream input interface configuration for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dscc_dispdec`: DSCC encoder configuration, DSC picture parameter set fields, status/error counters, memory power, and debug-bus rotation for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`: DC perfmon counter and control registers for perfmon instances 23-26.
- `dce_dc_dmu_dmcub_dispdec`: DMCUB memory-region offset/top-address fields, region 3 cache-window fields, and interrupt enable/ack/status/type fields through external interrupt acknowledge.

## APIs

The exported interface is a set of macros following the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register value, usually with an `L` suffix.
- Register block comments such as `//DSCC2_DSCC_PPS_CONFIG0` and address-block comments identify the register family but do not create C symbols.

The DSC top/control groups expose:

- `DSC_TOP{2..5}_DSC_TOP_CONTROL` fields for `DSC_CLOCK_EN`, `DSC_DISPCLK_R_GATE_DIS`, and `DSC_DSCCLK_R_GATE_DIS`.
- `DSC_TOP{2..5}_DSC_DEBUG_CONTROL` fields for debug enable and test clock mux selection.

The DSCCIF groups expose:

- `DSCCIF{2..5}_DSCCIF_CONFIG0` fields for underflow recovery enable, underflow interrupt enable/status, input pixel format, bits per component, and double-buffer update pending.
- `DSCCIF{2..5}_DSCCIF_CONFIG1` fields for input picture width and height.

The DSCC groups expose a repeated DSC encoder programming schema for instances 2-5:

- `DSCC{2..5}_DSCC_CONFIG0/1` fields for ICH reset behavior, slice counts, alternate ICH encoding, rate-control buffer model size, and ICH disable.
- `DSCC{2..5}_DSCC_STATUS` field for double-buffer register update pending.
- `DSCC{2..5}_DSCC_INTERRUPT_CONTROL_STATUS` fields for rate-buffer overflow/underflow occurrence bits, rate-control buffer model overflow bits, and matching interrupt-enable bits across buffer/model indices 0-3.
- `DSCC{2..5}_DSCC_PPS_CONFIG0` through `PPS_CONFIG22`, covering the DSC picture parameter set: version, PPS identifier, line-buffer depth, bits per component, bits per pixel, VBR/native format flags, chunk size, picture and slice dimensions, initial delays, scale values, BPG offsets, initial/final offsets, flatness QP thresholds, rate-control edge factors, target offsets, quantization limit pairs, and range-min/range-max/range-BPG fields for ranges 0-14.
- `DSCC{2..5}_DSCC_MEM_POWER_CONTROL` fields for memory power-down, power force, light sleep, shutdown, write/read margin, and memory PGEN.
- Error/statistic fields for squared error lower/upper values on R/Y, G/Cb, and B/Cr channels, maximum absolute errors, rate-buffer max fullness levels, and rate-control buffer model max fullness levels.
- `DSCC{2..5}_DSCC_TEST_DEBUG_BUS_ROTATE` fields for debug-bus selection, segment selection, rotation trigger/status, and write enable.

The DC perfmon groups expose counter-selection and measurement controls for the DSC-related perfmon instances:

- The chunk completes the tail of perfmon 22 counter value readback.
- `DC_PERFMON23` through `DC_PERFMON26` define `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- These fields cover counter mode, event select, clear, gate/disable controls, run and state selections, counter IDs, overflow/underflow direction, interrupt status/acknowledge bits for counters 0-7, and high/low readback selection.

The DMCUB groups expose the start of display microcontroller address-window and interrupt programming:

- `DMCUB_REGION{0,1,2,4,5,6,7}_OFFSET` and `_OFFSET_HIGH` split region offsets into a lower register with an 8-bit shift and a high 16-bit register.
- `DMCUB_REGION{0,1,2,4,5,6,7}_TOP_ADDRESS` pairs a 29-bit top address field with an enable bit at bit 31.
- `DMCUB_REGION3_CW{0..7}_BASE_ADDRESS`, `_TOP_ADDRESS`, `_OFFSET`, and `_OFFSET_HIGH` define base/top/enable/offset fields for eight region-3 cache windows.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, and `DMCUB_INTERRUPT_TYPE` define timer, inbox, outbox, GPINT, and undefined-address-fault bits.
- `DMCUB_INTERRUPT_STATUS` defines status bits for the same interrupt sources plus instruction-fetch fault and data-write fault status.
- `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, and `DMCUB_EXT_INTERRUPT_ACK` define external interrupt count/id, context id, and acknowledge fields.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is compile-time substitution by C preprocessor macros:

1. Driver code includes this header with the companion DCN 2.0 offset/address headers.
2. Register helpers combine `_MASK` and `_SHIFT` constants with values to construct read-modify-write payloads or extract field values from MMIO reads.
3. DSC programming code can reuse the repeated instance schema by selecting the concrete instance-specific macro family, for example DSCC2, DSCC3, DSCC4, or DSCC5.
4. Perfmon code can select counter events and read values using matching perfmon instance constants.
5. DMCUB control code can configure memory windows and interrupt handling using these masks, but the actual sequencing, locking, and polling are outside this chunk.

The only ordering implied by the text is organizational: each register's shift definitions are emitted before its masks, and repeated hardware instances are emitted in increasing instance order. The header does not encode legal write order, reset order, interrupt acknowledgement sequence, or polling loops.

## State And Side Effects

The chunk declares constants only. It has no local or global state, allocates no memory, performs no I/O, and causes no side effects by itself.

The represented state is hardware register state:

- DSC top clock/debug state for DSC instances 2-5.
- DSCCIF input format, dimensions, underflow status, and pending double-buffer update state.
- DSCC encoder state for slice layout, PPS fields, rate-control model, memory power, error accumulators, fullness statistics, and debug-bus behavior.
- Perfmon event-selection, run-control, state, counter-value, and interrupt state for perfmon instances 22-26, with perfmon 22 only partially visible in this chunk.
- DMCUB region-window base/top/offset/enable state and interrupt state for timer, mailbox, GPINT, undefined address, instruction fetch fault, data write fault, and external interrupt reporting.

Side effects arise only in consumers that use these macros for MMIO access. Status, acknowledge, interrupt-enable, and fault fields may have different read/write semantics even when they share the same bit number pattern across registers. The header names signal some intent, such as `_ACK`, `_INT_EN`, `_STATUS`, and fault fields, but do not encode access type or write-one-to-clear rules.

## Dependencies

This chunk depends on the larger generated AMD register-header ecosystem:

- Companion DCN 2.0 register address/offset definitions for the same register names. This file gives field positions but not the MMIO addresses.
- AMD display register helper macros/functions that apply mask/shift constants when reading or writing hardware registers.
- DSC encoder setup code that maps DRM/display DSC parameters into DSCC PPS fields and instance-specific register writes.
- DC perfmon code that understands counter event IDs, state-selection values, counter run controls, and readback sequencing.
- DMCUB boot/control/interrupt code that understands region-window layout, mailbox semantics, and fault handling.
- Hardware register metadata outside this chunk for reset values, valid enumerations, access type, clock/power domain constraints, and reserved-bit rules.

The repeated instance blocks depend on consistency with surrounding chunks. DSCC2-DSCC5, DSC_TOP2-DSC_TOP5, DSCCIF2-DSCCIF5, and DC_PERFMON23-DC_PERFMON26 have near-identical structures that likely correspond to repeated hardware pipes. Any generated-register consumer that assumes this symmetry must still use the correct concrete macro names for each instance.

## Risks And Edge Cases

- The line range begins in the middle of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`. Earlier status/shift definitions for the same register are outside this chunk, so a merged file report must combine the prior chunk to describe perfmon 22 completely.
- The DMCUB block is only partially visible. The next lines after this chunk continue with instruction-fetch fault address, data-write fault address, security control, and memory control fields, so this report cannot describe the full DMCUB programming surface.
- Many DSCC PPS fields are tightly packed multi-bit hardware values. The header gives bit geometry but not legal value ranges beyond mask width, so invalid DSC parameter encoding remains possible if consumers do not validate against DSC and hardware rules.
- The `DSCC*_INTERRUPT_CONTROL_STATUS` registers combine occurrence/status bits and interrupt-enable bits in one register family. Consumers must avoid confusing status fields with enable fields when acknowledging or masking errors.
- Several memory-power and DMCUB region fields may have power, clock, firmware, or security implications. The header does not indicate when it is safe to write them or whether writes require DMCUB reset/quiescence.
- DMCUB top address fields combine a 29-bit address with an enable bit at bit 31. Arithmetic or parser code that treats the whole mask as an address field could accidentally include the enable bit or truncate high address bits.
- Lower DMCUB offsets use `0xFFFFFF00L` with shift 8 and separate high 16-bit registers. Consumers need matching split-address assembly logic; using only the lower field would lose address bits.
- Generated names with long repeated prefixes are easy for manual code to mistype, especially across DSCC instance numbers and perfmon instance numbers that do not match one-to-one by numeric suffix.
- Constants use an `L` suffix. In normal kernel C this is expected, but external tooling or language bindings must preserve unsigned 32-bit behavior for masks such as `0x80000000L` and `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- Lines before 51972 contain the beginning of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`, including status and acknowledge shift definitions that pair with the visible masks in this chunk.
- Earlier chunks likely define DSC, DSCCIF, DSCC, and perfmon instances 0-1 or earlier repeated hardware instances, which are needed to explain the full generated instance pattern.
- Lines after 54450 continue the `dce_dc_dmu_dmcub_dispdec` block with DMCUB fault-address, security, and memory-control registers.
- Register address definitions are not in this chunk; the companion offset header is required to map these field masks to MMIO offsets.
- Actual call sites are outside this header, so this chunk alone cannot determine which DSC instances are enabled on a given ASIC, how perfmon counters are selected, or how DMCUB interrupts are acknowledged in driver control flow.
- Hardware access types, reset values, reserved-bit requirements, and legal enum values require external generated metadata or AMD hardware documentation not visible in this line range.
