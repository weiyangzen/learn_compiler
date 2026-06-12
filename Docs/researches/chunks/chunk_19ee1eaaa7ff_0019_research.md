# Chunk Research: chunk_19ee1eaaa7ff_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 45171-47876

## Scope

This chunk is a data-only slice of the generated GC 10.3.0 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The range starts in the middle of the `GC_CAC_ACC_*` accumulator-register family at `GC_CAC_ACC_CB6` and continues through power/CAC override registers, LUT pattern registers, fixed-pattern performance counters, and several indirect address blocks:

- continuation of GC CAC accumulator fields for graphics blocks such as CB, CP, DB, GDS, PA, SC, SPI, SQ, TCP, TD, EA, UTCL2, GE, SDMA, SP, GL1C, SQC, and RLC;
- `GC_CAC_OVRD_*` override select/value fields for the same broad block families;
- release/stall/power-break LUT pattern tables, fixed-pattern perf counters, and `HW_LUT_UPDATE_STATUS`;
- `addressBlock: secacind`, defining SE CAC ID/control/override fields;
- `addressBlock: spmglbind`, defining global SPM sample-delay fields;
- `addressBlock: spmind`, defining shader-engine/SA/WGP SPM sample-delay fields;
- `addressBlock: grtavfsind`, defining `RTAVFS_REG0` through part of `RTAVFS_REG160`.

The chunk contains 2,120 visible `#define` lines and 572 distinct register-name prefixes. It ends inside the `RTAVFS_REG160` definition after the `RTAVFSCPOAVGDIV7_MASK` macro, so the complete register definition continues in the next chunk.

## APIs And Data Defined

The public API surface is the macro namespace itself. Each field normally has a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`, containing the low-bit position for a field;
- `<REGISTER>__<FIELD>_MASK`, containing the 32-bit mask for that field.

Most CAC accumulator registers in this chunk are single-field 32-bit counters using `ACCUMULATOR_31_0` at shift `0x0` with mask `0xFFFFFFFFL`. This applies to many blocks and instances, including CB6-CB9, CP0-CP2, DB0-DB9, GDS0-GDS6, PA0-PA7, SC0-SC7, SPI0-SPI5, SX/SXRB/TA, TCP0-TCP11, TD0-TD10, RMI0-RMI3, EA0-EA5, UTCL2 subblocks, GE0-GE20, PMM, GL2C, GUS, PH, SDMA, GL1C, SQC, and RLC.

Some accumulator families split wider counters across paired lower/upper registers. `GC_CAC_ACC_SQ0_LOWER` through `GC_CAC_ACC_SQ8_LOWER` expose `ACCUMULATOR_31_0`, while the corresponding `*_UPPER` registers expose `ACCUMULATOR_39_32` plus an `UNUSED_0` high field. `GC_CAC_ACC_SP0_LOWER` through `GC_CAC_ACC_SP2_UPPER` follow the same lower/upper pattern.

`GC_CAC_OVRD_*` registers define `OVRRD_SELECT` and `OVRRD_VALUE` fields. The select/value widths vary by block cardinality: for example one-bit families such as PC, CU, SX, SXRB, TA, UTCL1, PMM, and RLC use masks `0x1` and `0x2`, while wider families such as CB/DB/UTCL2_ROUTER use ten select bits and GE/GE_HI use 16 select bits with value fields in the upper halfword.

The LUT and pattern-counter region defines:

- `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, and `PWRBRK_RELEASE_TO_STALL_LUT_*` first-pattern fields packed into 32-bit registers;
- `FIXED_PATTERN_PERF_COUNTER_1` through `FIXED_PATTERN_PERF_COUNTER_10`, each exposing a `PERF_COUNTER` field at shift `0x0` with mask `0x0001FFFFL`;
- `HW_LUT_UPDATE_STATUS`, with done/error/error-step fields for update tables 1 through 5.

`secacind` defines SE-local CAC selection and control fields: `SE_CAC_ID` identifies CAC block and signal IDs, `SE_CAC_CNTL` controls force-disable and threshold fields, and `SE_CAC_OVR_SEL`/`SE_CAC_OVR_VAL` provide full-width override selection/value masks.

The `spmglbind` and `spmind` blocks define SPM sample-delay fields. Nearly all visible sample-delay registers have the same layout: `SAMPLEDELAY` at bits 0-5 and `RESERVED` from bit 6 upward. The global block covers 61 visible register comments, including CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/CHCG/ATCL2/VML2/SDMA/GL2A/GL2C/EA/CHC/GE2SE sample delays. The SE-local block covers 95 visible register comments, including SPI/SQG/CBR/DBR/PA, SA0 and SA1 fixed blocks, and WGP00-WGP04 TA/TD/TCP subblocks.

`grtavfsind` defines RTAVFS fields for clock/power/voltage monitoring and control. `RTAVFS_REG0` through `RTAVFS_REG127` are mostly repeated CPO start/stop and ripple-count registers for CPO instances 0-63. `RTAVFS_REG128` onward adds control/status fields for voltage codes, ripple counters, FSM counters, PSM average/min-max controls for VDD and VREG, TRO temperature measurement/calibration, and the beginning of CPO average-divider programming in `RTAVFS_REG160`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated set of token-pasted constants consumed by C code elsewhere.

The expected consuming flow is:

1. A GC 10.3.0 source file includes this shift/mask header together with the matching register offset header.
2. Register access helpers paste symbolic register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
3. Drivers use the shift/mask constants to pack field values before MMIO writes or to unpack values after MMIO reads.
4. Hardware, not this header, performs the actual state transitions for CAC accumulation, override selection, SPM sampling, LUT updates, and RTAVFS control loops.

Bad constants in this chunk would affect control flow indirectly by causing later driver code to read, clear, set, or test the wrong bits. That can change power-accounting behavior, stall/release sequencing, SPM sample timing, RTAVFS feedback behavior, or status polling results without changing any C control-flow syntax.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware state layout.

State modeled by these fields includes:

- CAC accumulator counters for many graphics subblocks;
- CAC override select/value controls;
- LUT first-pattern configuration and update completion/error status;
- fixed-pattern performance counter values;
- SE CAC block/signal selection, CAC threshold, force-disable, and override registers;
- global and SE-local SPM sample-delay timing;
- RTAVFS CPO start/stop/ripple counts, voltage code outputs, min/max/average PSM values, temperature-ring oscillator controls, FSM counters, and CPO averaging divisors.

Reserved and unused fields are also part of the data contract. Consumers should preserve reserved bits during read-modify-write sequences unless a hardware programming guide says otherwise.

## Dependencies

- The corresponding offset header for register addresses is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; this chunk supplies bit layout only, not register addresses.
- The macros depend on conventional AMDGPU register access helpers and token-pasting macros that combine register names with `__SHIFT` and `_MASK` suffixes.
- CAC-related constants are expected to be consumed by graphics core power/activity accounting and override code using the `GC_CAC_*`, `SE_CAC_*`, LUT, and fixed-pattern counter register names.
- SPM sample-delay constants depend on SPM global and per-SE indirect register addressing. The address-block comments (`spmglbind`, `spmind`) indicate that callers also need the correct indirect-indexing path.
- RTAVFS constants depend on GR RTAVFS indirect register access and on higher-level voltage/frequency management code that knows the semantics of CPO, PSM, TRO, FSM, and voltage-code fields.
- Numeric masks use the generated header convention of unsigned-looking hexadecimal literals with an `L` suffix; downstream code must handle these as C integer constants without narrowing surprises.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Any renamed macro or changed numeric shift/mask can compile cleanly while programming the wrong hardware bits.
- The chunk begins mid-family. Earlier `GC_CAC_ACC_*` definitions, including adjacent CB and LDS entries, are outside this range; a local-only review cannot validate the complete accumulator sequence.
- The chunk ends mid-register at `RTAVFS_REG160`. Its masks for `RTAVFSCPOAVGDIVFINAL` and `RESERVED` are outside this range; a chunk-local parser must not treat `RTAVFS_REG160` as complete.
- Many repeated blocks intentionally share identical layouts. Mechanical deduplication or name normalization would break the macro API because the instance-specific register names are the public contract.
- `OVRRD_SELECT` and `OVRRD_VALUE` fields use block-specific widths. Copying a layout between override registers can silently truncate block instances or shift values into reserved bits.
- Several fields are named `RESERVED`, `UNUSED_0`, or similar. Driver writes should avoid treating those as free storage; future hardware or generated variants may assign meaning to those bits.
- RTAVFS registers encode control-loop, voltage, and temperature-sensor fields. Incorrect masks here can affect power-management feedback and may be higher risk than ordinary status-counter decoding.
- Address-block boundaries matter. `secacind`, `spmglbind`, `spmind`, and `grtavfsind` likely require different indexed addressing paths even though the macro shape is identical.

## Unresolved Cross-Chunk References

- Lines before 45171 contain the beginning of the `GC_CAC_ACC_*` accumulator family, including earlier instances that make this chunk's `CB6` start point a continuation rather than a standalone block.
- Lines after 47876 complete `RTAVFS_REG160`, define later RTAVFS registers, and then move into the next address block (`spiind` appears shortly after the continuation).
- Register offsets, base indices, and indirect-address selector values are not present in this shift/mask header slice; they must be resolved from the matching offset header and consumer code.
- The actual AMDGPU code paths that read/write these fields are outside this chunk, so access ordering, locking, read-modify-write policy, and reserved-bit preservation cannot be confirmed here.
- The generator source for these ASIC definitions is not visible in this repository slice, so the authoritative reason for instance counts, gaps, and field widths remains external.
