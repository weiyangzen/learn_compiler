# Chunk Research: chunk_d37a8a48a9e3_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`  
Line range: 12230-14842

## Scope

This chunk is a generated-style AMD GC 9.4.2 register bitfield header segment. It contains only preprocessor constants: `*_SHIFT` values and `*_MASK` values for hardware registers. There are no functions, structs, enums, includes, conditionals, or executable control-flow constructs in this line range.

The chunk starts in the middle of the `CB_COLOR5_INFO` register definition, continues through color-buffer slot 5/6/7 field masks, then covers several address blocks: `gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, and the beginning of `gc_padec`.

## APIs And Exported Surface

The public API surface is the macro namespace consumed by AMDGPU register programming code. Each register field is exposed through paired constants:

- `REGISTER__FIELD__SHIFT`: bit offset to use when placing or extracting a field.
- `REGISTER__FIELD_MASK`: bit mask covering the field in the 32-bit register word.

Visible register families include:

- Color-buffer render target macros for `CB_COLOR5_*`, `CB_COLOR6_*`, and `CB_COLOR7_*`. These define base addresses, extended base bits, dimensions/views, surface format and number type fields, DCC controls, CMASK/FMASK base fields, fast-clear words, and DCC base fields.
- `gc_gfxudec` command-processor/user-data style registers. This includes EOP done/fence address and data fields, streamout and primitive/stat counter fields, scratch registers, append and atomic pre-operation fields, GDS atomic pre-operation fields, semaphore/wait timer fields, CP coherent-operation fields, CP DMA ME/PFP command/address fields, IB/CE command buffer address and size fields, EOP control fields, completion status fields, metadata and indirect draw/dispatch addresses, index buffer fields, GDS backup fields, sample status, ME coherent-operation fields, thread trace and cache controls, depth/DB counters, GDS read/write/atomic/OA fields, and SPI configuration/wave-limit fields.
- `gc_grbmdec` GRBM fields for global graphics control, skew, status, power, soft reset, clock enable, wait-idle clocks, read/write error reporting, interrupt/trap reporting, chip revision, queue/VMID/ME/pipe selection, IH credit, UTCL2 invalidation ranges, fence ranges, scratch registers, and async VF programming violation data.
- `gc_hypdec` hypervisor and virtualization-visible fields for CP/RLC microcode address/data registers, GRBM save/restore select/data registers, CAM index/data, RLC GPU IOV virtual-function enable/config/timer/doorbell/mask/semaphore/scheduler/interrupt/status/ucode/scratch/F32/SDMA state registers.
- The beginning of `gc_padec` VGT/IA/WD front-end fields, including VGT vector eject, DMA FIFO depths, draw-init FIFO depth, last-copy state, VGT cache invalidation controls, streamout delay, FIFO depths, GS vertex reuse, MC latency control, IA busy status, VGT busy status, and the first `WD_CNTL_STATUS` shift fields.

## Control Flow

There is no runtime control flow in this chunk. The compile-time flow is purely textual macro availability after preprocessing. Downstream C code includes this header and combines the masks/shifts with register offsets from companion headers to encode register writes and decode register reads.

The organization is sequential by hardware address block and then by register. The visible transitions are:

- The chunk begins inside the preceding color-buffer block.
- `gc_gfxudec` starts at line 12540.
- `gc_grbmdec` starts at line 13842.
- `gc_hypdec` starts at line 14267.
- `gc_padec` starts at line 14729 and continues beyond this chunk.

## State Model

This header does not allocate or mutate software state. The state represented by the macros is GPU hardware state:

- Render-target slot state for color buffer slots 5-7, including base addresses, tiling/swizzle modes, format interpretation, DCC compression controls, clear values, and metadata addresses.
- Command-processor state for fences, streamout accounting, statistics collection, DMA/coherency operations, indirect buffer addresses, metadata, indirect dispatch/draw addresses, and synchronization primitives.
- GRBM global state for graphics block busy reporting, power/clock/reset control, error/trap reporting, queue selection, interrupt credits, and address invalidation windows.
- Hypervisor/IOV state for microcode access, virtual-function enablement, scheduler state, doorbell state, interrupt state, SDMA preempt/save/restore status, and VM busy bitmaps.
- Front-end pipeline state for VGT/IA/WD FIFO depths, cache invalidation, streamout delay, primitive/eject controls, and busy indicators.

Most fields are full-width data/address fields or small control fields in 32-bit registers. Several address-low fields begin at bit 2 and use `0xFFFFFFFC`, implying 4-byte alignment. Extended base registers commonly expose an 8-bit high portion with `0x000000FF`.

## Dependencies

The constants depend on the hardware register naming and bit layout for AMD GC 9.4.2. Correct use normally requires companion generated headers that provide register addresses, plus AMDGPU helper macros or inline code that shift, mask, write, and read register fields.

The chunk has no local include dependencies, but it is semantically coupled to:

- Earlier and later sections of `gc_9_4_2_sh_mask.h`, because some register families begin before this chunk or continue after it.
- Address-definition headers for the same ASIC/IP block, likely the matching `gc_9_4_2_offset.h` or similarly named generated files.
- AMDGPU driver code that programs CB, CP, GRBM, RLC, VGT, IA, WD, GDS, DB, SQ/SQC, and SPI registers using these exact macro names.

## Risks And Correctness Concerns

- Manual edits are high risk. A wrong mask or shift compiles cleanly but can silently program the wrong hardware bits.
- The chunk starts and ends mid-register-family. A consumer reviewing only this chunk would miss the complete definitions for `CB_COLOR5_INFO` and `GC_USER_PRIM_CONFIG`/nearby `gc_padec` registers.
- Many fields are duplicated by pattern across indexed registers, such as `CB_COLOR6_*` and `CB_COLOR7_*` or SDMA status registers. Copy/paste or generator drift in one slot can affect only a subset of render targets or engines and be hard to diagnose.
- Some fields are marked reserved or obsolete but still have masks. Downstream code should avoid treating those as stable programmable features unless other AMDGPU code or hardware documentation confirms their use.
- Address fields split low/high portions and sometimes omit low alignment bits. Incorrect composition across low/high macros can produce truncated or misaligned GPU addresses.
- Virtualization and hypervisor fields in `gc_hypdec` touch VF scheduling, doorbells, reset, RLC response, SDMA preempt/save/restore, and interrupt controls. Misuse can affect SR-IOV isolation or recovery behavior.
- Busy/status fields are snapshots of hardware state. Polling code that consumes these masks needs ordering, timeout, and reset/error handling outside this header.

## Unresolved Cross-Chunk References

- `CB_COLOR5_INFO` begins before line 12230. This chunk only includes the tail masks from `NUMBER_TYPE_MASK` through `CMASK_ADDR_TYPE_MASK`; the corresponding register comment and `*_SHIFT` definitions are in the previous chunk.
- The larger color-buffer sequence began before this chunk with earlier `CB_COLOR*` slots and may establish the pattern for slots 0-4. This chunk only completes slots 5-7.
- `gc_gfxudec` starts in this chunk, but its semantic consumers and register address constants are outside this file or outside this chunk.
- `gc_padec` continues after line 14842. This chunk ends after the `WD_CNTL_STATUS__WD_ADC_BUSY__SHIFT` macro, before the visible `WD_CNTL_STATUS` masks and following `CC_GC_PRIM_CONFIG`/`GC_USER_PRIM_CONFIG` definitions.
- Any final per-file report must merge this with adjacent chunks to describe the full header guard, generation provenance if present, complete address-block ordering, and complete macro coverage.
