## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 2.0.1 display hardware. It contains `__SHIFT` and `*_MASK` macros only, defining how driver code packs/unpacks MMIO register fields for multiple display pipeline blocks. There is no executable logic here; the value is in the ABI-like contract between software and silicon.

- Purpose:
  - Encodes bit positions and masks for display controller registers in several hardware blocks: `MPCC_OGAM3/4`, `MPC_OUT*_CSC`, `FMT0/1`, `DPG0/1`, `OPPBUF0/1`, `OPP_PIPE0/1`, `OPP_TOP`, `ODM0/1`, and `OTG0/1`.
  - Supports register programming for gamma/output LUTs, color space conversion, output formatting/dithering, test pattern generation, output buffering/pipelining, output data merger input control, and timing generator setup.

- Important symbols and configuration surfaced in this chunk:
  - `MPCC_OGAM3_*` / `MPCC_OGAM4_*`:
    - LUT programming and segmented curve metadata via `MPCC_OGAM_MODE`, `LUT_INDEX`, `LUT_DATA`, `LUT_RAM_CONTROL`.
    - Region tables `RAMA_REGION_*` and `RAMB_REGION_*` expose `LUT_OFFSET` and `NUM_SEGMENTS` packing for many piecewise regions.
    - Start/slope/end controls are split per color channel (`_B`, `_G`, `_R`), which implies independent per-channel curve programming.
  - `MPC_OUT*_CSC_*`:
    - Output CSC coefficient format and coefficient matrices for outputs 0 and 1.
    - Coefficients are packed as paired 16-bit fields (`C11/C12`, `C13/C14`, etc.) with separate `A` and `B` banks.
  - `FMT0_*` / `FMT1_*`:
    - Output formatter controls for clamp, dynamic expansion, pixel encoding/subsampling, truncation, spatial/temporal dithering, random seeds, stereo width, 4:2:0 memory power, and 4:2:2 edge handling.
    - `FMT_CONTROL` and `FMT_BIT_DEPTH_CONTROL` are central: they combine encoding mode, subsampling, dither mode/depth, FRC selection, and double-buffer pending state.
  - `DPG0_*` / `DPG1_*`:
    - Digital pattern generator controls for enable/mode/dynamic range/bit depth/resolution, ramp behavior, colors, and status.
  - `OPPBUF*`, `OPP_PIPE*`, `OPP_TOP_*`:
    - Output pixel processor buffer geometry/segmentation, 3D dummy data, per-pipe clocking/bypass, and top-level clock gates.
  - `ODM0_*` / `ODM1_*`:
    - OPTC input-side control for source selection, data format, DSC bytes-per-pixel/slice width, underflow interrupt/status, and clock gating.
  - `OTG0_*` / partial `OTG1_*`:
    - Full timing-generator field layout: totals, blank/sync windows, triggers, master enable, interlace/stereo, CRC capture, DRR/vtotal control, update locking, interrupts, GSL sync, blank/black colors, and startup/update timing.
    - `OTG0_OTG_DOUBLE_BUFFER_CONTROL`, `OTG0_OTG_GLOBAL_SYNC_STATUS`, and `OTG0_OTG_GLOBAL_CONTROL*` are especially integration-heavy because they coordinate safe timing updates.

- Dependencies and integration role:
  - This header depends on matching register-address definitions elsewhere; by itself it only describes field layout, not register offsets.
  - It is meant to be consumed by low-level DRM/AMD display code that reads/writes registers, usually by masking/shifting values into 32-bit words.
  - Repeated suffixes (`0/1`, `3/4`, `A/B`, `R/G/B`) show direct mapping to hardware instances and banks rather than abstract software structures.

- Risks:
  - Heavy repetition makes copy/paste or generation errors hard to spot; many blocks differ only by unit index.
  - No type safety or range checking: invalid values can still be shifted into fields unless callers validate widths themselves.
  - Bitfield programming order matters for blocks with explicit double-buffer or pending bits; misuse can cause torn updates or transient invalid hardware state.
  - The chunk ends mid-definition in `OTG1_OTG_PIXEL_DATA_READBACK0`, so this is not a complete view of the file.

- Study notes:
  - Read these macros as hardware schema, not business logic.
  - Group study by block:
    - `MPCC_OGAM*` for LUT/gamma pipeline
    - `MPC_OUT*_CSC` for matrix color conversion
    - `FMT*` for output format and dithering
    - `DPG*` for test pattern generation
    - `ODM*` for output data merge input selection/DSC formatting
    - `OTG*` for timing and synchronization
  - The consistent `__SHIFT` + `_MASK` pairing indicates the driver likely uses common register-field helper macros/macros/functions to compose values.
