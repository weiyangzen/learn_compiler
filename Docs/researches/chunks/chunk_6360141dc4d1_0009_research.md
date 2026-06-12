# Chunk Research: chunk_6360141dc4d1_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 19596-22313

## Scope

This chunk is a generated AMD GC 9.2.1 register field header fragment. It contains only C preprocessor constants: field `__SHIFT` offsets and `_MASK` bit masks for memory-mapped GPU registers. There are no functions, structs, enums, storage definitions, branches, loops, or direct register writes in this range.

The range contains 2,105 `#define` entries: 1,053 shift constants and 1,052 mask constants. It starts in the middle of `CB_COLOR2_ATTRIB2` and ends in the middle of `CPF_PERFCOUNTER1_SELECT`.

## APIs And Exports

The exported surface is a macro API consumed by AMDGPU kernel code and related generated register headers. Callers combine these constants with register addresses from companion `*_d.h` headers and helper macros from AMDGPU register access code.

Visible macro naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit index for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the raw 32-bit register value.
- One-bit and full-width fields are represented the same way as multi-bit fields.

Major register groups exported in this slice:

- Color buffer target registers for `CB_COLOR2` through `CB_COLOR7`, including base addresses, surface attributes, view/mip selection, format/blend/compression info, DCC control, CMASK/FMASK addresses, clear words, and DCC base registers.
- `gc_gfxudec` command processor and graphics user data/status registers, including EOP/fence completion addresses, primitive/pipe statistics, scratch registers, append/atomic/GDS pre-op registers, semaphore wait/signaling addresses, DMA control and command fields, coherency controls, IB/ring offsets and buffer sizes, metadata/draw/dispatch/index addresses, VGT/IA/PA/SQ/SQC/GDS/SPI controls, and thread trace controls.
- `gc_perfddec` performance counter readback registers across CPG, CPC, CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI blocks.
- `gc_utcl2_atcl2pfcntrdec` ATC L2 performance counter low/high register field constants.
- `gc_utcl2_vml2prdec` MC VM L2 performance counter low/high register field constants.
- Start of `gc_perfsdec` performance counter select registers for CPG, CPC, and CPF.

## Control Flow

There is no runtime control flow in this chunk. The generated constants influence runtime control flow indirectly when included by C code that constructs register values, decodes status fields, enables counters, configures DMA, polls completion/status bits, or programs graphics pipeline state.

The file order is meaningful for human/generator traceability, not execution. It follows register block comments such as `// addressBlock: gc_gfxudec`, then emits the fields for registers in that address block.

## State Model

No C state is stored here. The constants describe hardware state layout:

- `CB_COLORn_*` fields describe render target state for color buffers 2-7. Examples include base addresses split across low/ext registers, mip dimensions, slice ranges, pixel format, numeric type, component swap, fast clear, DCC enablement, CMASK/FMASK/DCC bases, and clear values.
- `CP_*` fields describe command processor-visible memory addresses, fences, scratch storage, DMA source/destination/control words, coherency request controls, indirect buffer positions, and completion status.
- `VGT`, `IA`, `PA`, `SQ`, `SQC`, `SPI`, `GDS`, `DB`, and related prefixes describe graphics pipeline control/status fields and counters.
- `*_PERFCOUNTER*_LO/HI` fields describe 32-bit low/high halves of performance counter values; some high registers also include compare or selector fields depending on block.
- `*_PERFCOUNTER*_SELECT*` fields describe event selection, SPM mode, and counter mode packing for performance monitoring.

Every macro assumes a 32-bit register word unless it represents an address half or full-width value field. Many address fields are named `BASE_256B`, indicating the stored value is 256-byte granularity rather than a byte address.

## Dependencies

This chunk depends on consumers knowing the matching register addresses and access helpers outside this file. The masks and shifts are insufficient by themselves: they must be paired with generated register offset headers, AMDGPU `RREG32`/`WREG32`-style accessors, packet-building code, or bitfield helper macros.

Implicit dependencies include:

- Generated ASIC register naming conventions shared across AMDGPU headers.
- Hardware documentation or generated source data for GC 9.2.1 register layouts.
- Companion chunks of this same file for earlier and later register definitions that are cut by this chunk boundary.
- Driver code that treats `L`-suffixed constants as register-width masks and combines them with unsigned integer operations.

## Risks

- Boundary incompleteness: this range starts after the first three `CB_COLOR2_ATTRIB2` shift constants and the `MIP0_HEIGHT_MASK`, so a reader of only this chunk sees an incomplete register definition.
- Boundary incompleteness: this range ends before the remaining masks for `CPF_PERFCOUNTER1_SELECT`, so the select-register definition is incomplete here.
- Copy/generator drift risk is high because many `CB_COLORn` groups are repeated with only the color target index changed. A single wrong mask or shift would silently program the wrong hardware bits.
- Register address/base macros are not visible here. Consumers must not infer offsets from this header; these are field definitions only.
- Mask and shift constants do not encode valid enumerated values. Callers still need valid field value domains for formats, swizzle modes, counter events, DMA command modes, coherency actions, and thread trace settings.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` must be handled with the unsigned width expected by the existing driver helpers to avoid signedness surprises in ad hoc code.
- Several registers describe addresses split into low/high or base/ext fields. Incorrect recombination or forgetting granularity such as `BASE_256B` can create invalid GPU addresses.

## Unresolved Cross-Chunk References

- Lines before 19596 define the beginning of `CB_COLOR2_ATTRIB2`, specifically the comment, `MIP0_HEIGHT`, `MIP0_WIDTH`, `MAX_MIP` shifts, and `MIP0_HEIGHT_MASK`.
- Later chunks after 22313 define the rest of `CPF_PERFCOUNTER1_SELECT`, including `SPM_MODE_MASK`, `CNTR_MODE1_MASK`, and `CNTR_MODE0_MASK`, then continue into `CPF_PERFCOUNTER0_SELECT1` and more performance select registers.
- Earlier chunks likely define `CB_COLOR0` and `CB_COLOR1` equivalents. This chunk shows the repeated pattern for color targets 2-7 but not the full render-target series.
- Companion generated address headers, likely adjacent `gc_9_2_1_d.h` or similar files, are needed to bind these field macros to actual register offsets.
- Driver code using these macros is outside the chunk, so actual write/read ordering, lock requirements, reset sequencing, and ASIC feature guards cannot be verified from this fragment alone.
