# Chunk Research: chunk_b6cfe1c3475c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 47877-49396

## Scope

This chunk is the final slice of the generated AMD GC 10.3.0 shader/register shift-mask header. It contains C preprocessor constants only: field shift macros named `...__SHIFT` and field mask macros named `..._MASK`, plus register-family comments, address-block comments, and the file-closing `#endif`.

The range starts inside the tail of `RTAVFS_REG160`, covers complete field layouts for `RTAVFS_REG161` through `RTAVFS_REG165`, then moves through the `spiind`, `sqind`, and `didtind` address blocks. It ends at the end of the source file. I counted 1,314 visible `#define` lines in this range: 656 shift macros and 658 mask macros. The extra masks are the opening `RTAVFS_REG160__RTAVFSCPOAVGDIVFINAL_MASK` and `RTAVFS_REG160__RESERVED_MASK`, whose matching shifts are before this chunk.

There are no functions, structs, enums, inline helpers, executable statements, or local variables in this chunk. Its API surface is the generated macro namespace used by AMD GPU register access code.

## APIs And Data Defined

- `RTAVFS_REG160` tail macros expose the final CPO average-divider and reserved masks only; the earlier fields and shifts are in the previous chunk.
- `RTAVFS_REG161` defines packed proportional/integral tuning fields `RTAVFSKP0-3` and `RTAVFSKI0-3`.
- `RTAVFS_REG162` defines voltage-code fields `RTAVFSV1`, `RTAVFSV2`, `RTAVFSV3`, plus binary-search and hardware-calibration control bits.
- `RTAVFS_REG163` exposes the RTAVFS FSM state field and reserved upper half.
- `RTAVFS_REG164` defines gain-band or guard-band style byte fields for V1, V1/V2, V2/V3, and V3 ranges.
- `RTAVFS_REG165` exposes a full-width `RTAVFSRIPPLECNTREAD` readback field.
- `SA_WGP_BLK_ID` in `addressBlock: spiind` defines the block identifier, WGP side, and shader-array ID fields used to select or describe a WGP block.
- `SQ_DEBUG`, `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, and `SQ_DEBUG_STS_LOCAL` define shader queue debug and busy-status fields, including global FIFO levels, busy state, interrupt-message busy, wave levels per SA, and local SQ/IS/IB/ARB/EXP/BRMSG/VM busy bits.
- `SQ_WAVE_*` macros define wave debug/state readback and control fields: active/valid slots, mode flags, wave status flags, trap status, hardware IDs, GPR/LDS allocation, instruction-buffer status, program counter low/high words, current instruction word, scratch address, POPS packer state, scheduler mode, VGPR offset, shader cycle counter, temporary trap registers `TTMP0-15`, `M0`, and `EXEC_LO/HI`.
- `SQ_INTERRUPT_WORD_AUTO`, `SQ_INTERRUPT_WORD_ERROR`, and `SQ_INTERRUPT_WORD_WAVE` define packed interrupt message formats. These include thread-trace event bits, error detail/type, privilege, wave/SIMD/WGP/SE addressing, and high-bit `ENCODING` fields.
- `addressBlock: didtind` contains repeated Dynamic Inductive Droop Throttling field layouts for four hardware domains: `DIDT_SQ`, `DIDT_DB`, `DIDT_TD`, and `DIDT_TCP`.
- Each DIDT domain has `CTRL0`, `CTRL1`, `CTRL2`, `CTRL_OCP`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall-pattern registers, MPD scale-factor registers, stall-release controls/status, weight registers, EDC controls, EDC thresholds/patterns/timers, throttle controls, EDC stall delays, EDC status/overflow/readback counters, and PCC performance counters.
- The final `DIDT_*_STALL_EVENT_COUNTER` macros expose full-width stall-event counters for SQ, DB, TD, and TCP.

## Control Flow

There is no runtime control flow in this chunk. The only flow is compile-time token expansion by consumers:

1. GC 10.3.0 driver code includes this shift/mask header with the matching register offset header.
2. Register helper macros or table initializers refer to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. Read/modify/write helpers use the mask to clear a field and the shift to encode or decode the field value.
4. Hardware behavior changes indirectly through MMIO or indirect register accesses against RTAVFS, SPI/SQ, or DIDT registers.

Because this is generated register data, an incorrect macro does not add C control flow, but it can redirect downstream hardware control flow: polling may observe the wrong busy/status bit, trap handlers may decode the wrong wave state, and power/throttling code may program the wrong DIDT field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe 32-bit and, for the SQ interrupt words, wider packed hardware fields. Several interrupt-word masks exceed 32 bits, for example masks covering `SE_ID`, `WGP_ID`, and `ENCODING` positions above bit 31.
- RTAVFS fields represent voltage/FSM/tuning state used by adaptive voltage/frequency scaling logic.
- `spiind` and `sqind` fields represent indirect-addressed shader hardware state. Consumers can inspect or manipulate wave execution state, debug status, trap status, register allocation, program counters, temporary trap registers, execution masks, and interrupt payload formatting.
- DIDT fields represent power-management and throttling state. Consumers can enable/reset DIDT logic, configure stall thresholds and patterns, select throttle modes, control auto-release behavior, program per-level weights and MPD scale factors, configure EDC throttling, read EDC FSM/throttle/overflow state, and read full-width event/performance counters.
- Status, control, and clear fields are intermixed. Examples include `DIDT_STALL_EVENT_COUNTER_CLEAR`, DIDT FSM-state fields, EDC overflow status/counters, EDC software reset, forced stall bits, SQ busy bits, and wave trap/status fields.
- The repeated DIDT register families are state-separate by prefix. `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*` share a common layout pattern but address different graphics blocks.

## Dependencies

- The matching register-address header is expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; this chunk only defines field positions and masks.
- Consumers depend on AMD register access wrappers for indirect address spaces. The address-block comments identify `spiind`, `sqind`, and `didtind`, so the matching offset/register-access path must use the correct indirect aperture.
- SQ wave-state consumers likely include GPU debugging, trap, context-save/restore, interrupt, and diagnostics code. Similar constants appear in KFD trap-handler assembly, though those assembly files define their own local constants rather than necessarily including this header directly.
- DIDT consumers are power-management and throttling code paths that program droop-throttling tables through DIDT indirect registers.
- Correct semantics depend on the GC 10.3.0 ASIC register database that generated this file. The header does not encode reset values, access permissions, write-one-to-clear policy, volatile behavior, legal value ranges, or sequencing requirements.
- The file-level include guard begins before this chunk and closes at line 49396, so this range depends on earlier chunks for the guard open and earlier register families.

## Risks And Invariants

- Macro spelling is an API. Token-pasting register helpers require exact register names, field names, and suffixes; renaming a macro can break builds even if the numeric value is unchanged.
- Shift/mask pairs must remain synchronized. A mask with the wrong width or low bit will compile cleanly but can corrupt adjacent hardware fields.
- The opening `RTAVFS_REG160` masks are boundary artifacts. Any per-register completeness check must merge this chunk with the previous range before evaluating `RTAVFS_REG160`.
- The DIDT blocks are highly repetitive across SQ, DB, TD, and TCP. Generator drift or manual copy errors can be hard to see because most fields intentionally share the same layout.
- Some field names include `UNUSED` or `RESERVED`, but masks are still provided. Consumers should avoid writing arbitrary values to reserved areas unless the hardware programming sequence explicitly requires preserving or setting them.
- Status and clear fields need access-policy knowledge from outside this header. Treating clear/status bits as normal read/write configuration can lose event information or trigger unintended clears/resets.
- The SQ wave registers expose live execution context. Incorrect writes or debug selection around fields like `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_PC_*`, `SQ_WAVE_EXEC_*`, and `SQ_WAVE_TTMP*` could affect halted/debugged waves or misdecode diagnostics.
- High-bit interrupt-word masks such as `0xC000000000L` depend on the C implementation treating the literal width as large enough for those values. Consumers storing them in 32-bit temporaries would truncate the field masks.
- This chunk is generated-style hardware data. Manual edits should be treated as high risk and validated against regenerated output or an authoritative register specification.

## Unresolved Cross-Chunk References

- Lines before 47877 contain the start of `RTAVFS_REG160`, including the shift definitions for the two masks visible at the chunk start.
- Earlier chunks contain the top of the file, include guard opening, earlier GC 10.3.0 register families, and the beginning of the RTAVFS register sequence.
- The matching offset header and any `ix...` register-address macros are outside this file slice.
- Runtime call sites that use these masks are outside the chunk, so access direction, polling behavior, reset ordering, and write-clear policy cannot be proven here.
- The exact ASIC-generation source for this header is not visible in the chunk; repeated DIDT equivalence and reserved-bit meanings must be verified against that source if correctness is questioned.
