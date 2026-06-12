# Chunk Research: chunk_4df53e3788a1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 7417-7450

## Scope

This chunk is the final slice of a generated-style AMD GC 9.4.3 register offset header. It is data-only C preprocessor content: no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals appear in the requested range.

The visible lines define 31 `ixSQ_*` indirect Shader Queue register address constants in the `sqind` address block and then close the file include guard with `#endif`. The chunk starts in the middle of the SQ wave indirect register list and includes the end of the file.

## APIs And Data Defined

The public API surface is a set of preprocessor macros used as SQ indirect register indices:

- `ixSQ_WAVE_INST_DW1` through `ixSQ_WAVE_FLUSH_IB`: instruction-buffer/debug-related wave registers at indices `0x001b` through `0x001e`.
- `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`: temporary trap register indices at `0x026c` through `0x027b`.
- `ixSQ_WAVE_M0`: wave `M0` register index `0x027c`.
- `ixSQ_WAVE_EXEC_LO` and `ixSQ_WAVE_EXEC_HI`: low/high halves of the wave EXEC mask at `0x027e` and `0x027f`.
- `ixSQ_INTERRUPT_WORD_AUTO_*`, `ixSQ_INTERRUPT_WORD_CMN_*`, and `ixSQ_INTERRUPT_WORD_WAVE_*`: multiple symbolic views of interrupt word fields, all mapped to index `0x20c0`.

These are `ix`-prefixed indirect register offsets rather than `reg` MMIO offsets. They are intended to be supplied as the `INDEX` field when accessing SQ indirect data registers, not directly passed as normal SOC15 MMIO register offsets.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Continue the `sqind` wave register index list already opened before this range.
2. Define TTMP, M0, and EXEC wave state indices.
3. Define alias-like interrupt word indices sharing the same `0x20c0` address.
4. Close the include guard for the header.

Runtime control flow exists in consumers such as `gfx_v9_4_3.c`, where helper functions program `regSQ_IND_INDEX`, read `regSQ_IND_DATA`, and pass some of these `ixSQ_*` constants into `wave_read_ind()`.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly control which SQ wave/debug state is selected by consumer code. For example, `gfx_v9_4_3_read_wave_data()` reads `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_IB_DBG0`, and `ixSQ_WAVE_M0` through SQ indirect access to collect wave debug data. If an index here is wrong, consumers may read the wrong wave state, misreport debug snapshots, or access an unsupported SQ indirect location.

The repeated interrupt-word names all share one numeric address. That indicates different symbolic interpretations of the same underlying SQ interrupt word rather than separate storage locations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c` includes `gc/gc_9_4_3_offset.h` and uses visible macros such as `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_IB_DBG0`, `ixSQ_WAVE_M0`, `ixSQ_WAVE_EXEC_LO`, and `ixSQ_WAVE_EXEC_HI` in wave debug readout.
- The same consumer uses `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and `SQ_IND_INDEX__*` field masks/shifts from the surrounding GC 9.4.3 offset and shift/mask headers to perform indirect reads.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c` also include the GC 9.4.3 offset and shift/mask headers, although the visible wave-index macros are most directly tied to the GFX wave-debug path.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c` includes the matching `gc/gc_9_4_3_sh_mask.h`; field layout and offset definitions must remain synchronized across the generated GC 9.4.3 register headers.
- Hardware register metadata generation is an external dependency. This header records the generated contract, but the local file alone does not prove the silicon-level correctness of each index.

## Risks And Invariants

- Boundary risk: the chunk begins at `ixSQ_WAVE_INST_DW1`; related wave state indices such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_INST_DW0` are immediately before this line range.
- These constants are SQ indirect indices, not normal MMIO offsets. Passing them to direct register access helpers would target the wrong address space.
- The TTMP sequence is contiguous from `0x026c` through `0x027b`, followed by `M0` at `0x027c` and EXEC at `0x027e`/`0x027f`. Gaps or off-by-one edits in this sequence could corrupt wave debug data interpretation.
- `ixSQ_WAVE_EXEC_LO` and `ixSQ_WAVE_EXEC_HI` are a split 64-bit concept. Consumers must preserve low/high ordering when serializing wave data.
- The interrupt word macros intentionally alias to `0x20c0`. Treating `AUTO`, `CMN`, and `WAVE` variants as separate physical registers would be a consumer-side interpretation bug.
- Macro names are global after inclusion. Including incompatible ASIC-family register headers in one translation unit can produce duplicate definitions or select the wrong SQ register-map version.
- The final `#endif` closes the file guard opened at the top of the file; removing or moving it would affect all inclusions of this generated header.

## Unresolved Cross-Chunk References

- The beginning of the `sqind` address block is before this chunk, including the `// addressBlock: sqind` comment and the base-address comment.
- Earlier wave state indices needed for a complete wave debug register set are before this range, including `ixSQ_DEBUG_STS_LOCAL`, `ixSQ_DEBUG_CTRL_LOCAL`, `ixSQ_WAVE_VALID_AND_IDLE`, `ixSQ_WAVE_MODE`, `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_TRAPSTS`, `ixSQ_WAVE_HW_ID`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_INST_DW0`.
- The file-level license, include-guard opening, and all earlier GC register blocks are outside this chunk.
- Bit-level field definitions for `regSQ_IND_INDEX` and related direct MMIO access registers are in the matching `gc_9_4_3_sh_mask.h` and earlier portions of this offset header, not in this final slice.
- Actual sequencing for selecting wave/SIMD/XCC, issuing forced indirect reads, and serializing the result buffer lives in consumer driver code such as `gfx_v9_4_3.c`, not in this macro-only header chunk.
