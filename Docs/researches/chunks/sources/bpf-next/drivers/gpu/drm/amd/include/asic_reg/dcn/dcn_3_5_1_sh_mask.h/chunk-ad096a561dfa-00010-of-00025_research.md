## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

**Purpose:** Partial hardware register field definition header for AMD Display Core Next 3.5.1. This chunk contains C preprocessor `#define`s for register bit shifts and masks used to encode/decode fields in 32-bit MMIO registers.

**Important symbols/configuration:** The visible region defines repeated per-instance field metadata for display blocks:
- `FMT0` through `FMT3`: formatter clamp, dynamic expansion, pixel encoding, dithering, 4:2:0/4:2:2 controls.
- `DPG0` through `DPG3`: display pattern generator enable, mode, dimensions, ramp, color, segment, status fields.
- `OPPBUF0` through `OPPBUF3`: output pixel processor buffer active width, segmentation, overlap, pixel repetition, 3D parameters.
- `OPP_PIPE0` through `OPP_PIPE3` and `OPP_PIPE_CRC0` through `OPP_PIPE_CRC3`: pipe clock/bypass controls and pipe CRC control/result fields.
- `OPP_TOP_CLK_CONTROL`, `OPP_ABM_CONTROL`: top-level OPP clock and ABM selector fields.
- `DSCRM0` through `DSCRM3`: DSC forward enable/source/status fields.
- `DC_PERFMON14_*`: performance counter control, state, interrupt, high/low value fields.
- `ODM0` through `ODM3`: OPTC input source, format, DSC byte/pixel, width, clock, memory, underflow controls.
- `OTG0` and much of `OTG1`: timing generator horizontal/vertical totals, blanking/sync, triggers, stereo, snapshots, interrupts, update locks, CRC windows/data, static screen, DRR, GSL, clock and global sync fields.

**Dependencies:** This chunk has no includes, functions, structs, or runtime dependencies. It depends on consumers using consistent naming conventions for register access helpers elsewhere: each field generally has a `__SHIFT` and matching `_MASK` macro. The masks use `L` integer suffixes and assume 32-bit register layouts.

**Integration role:** These macros are ABI/binary-tooling-relevant because they define exact hardware bit positions. Driver code can compose register writes by shifting values with `__SHIFT` and masking with `_MASK`, or extract fields from readback registers. The repeated suffix pattern suggests these are generated from ASIC register specifications and paired with address-definition headers.

**Risks:** Incorrect values here would cause silent hardware misprogramming: wrong color formatting, timing, CRC, clock gating, DSC/ODM routing, interrupt behavior, or performance counter reads. Many fields are status/ack/clear bits; treating clear or ack masks as normal writable state can have side effects. Because the chunk begins and ends mid-file, file guards, register addresses, and the tail of `OTG1_OTG_CRC_SIG_BLUE_CONTROL_M...` are not visible.

**Study notes:** Treat this as declarative hardware metadata, not logic. The main structure is block instance prefix + register name + field name + `__SHIFT`/`_MASK`. Useful review checks are consistency between repeated instances (`FMT1`/`FMT2`/`FMT3`, `OTG0`/`OTG1`) and verifying mask width matches the shift and expected field size.
