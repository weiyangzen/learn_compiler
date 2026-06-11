## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for register field shifts and masks, used by DRM AMD display code to pack, update, and decode MMIO register fields without hard-coded bit arithmetic.

Important visible register groups:

- `ABM1`, `ABM2`, `ABM3`: adaptive backlight management / ambient brightness related fields. They include PWM levels, ABM enable/bypass, ACE slopes/offsets/thresholds, histogram/luma statistics, sample-rate controls, read-progress status, missed-frame clear bits, and master/register lock bits.
- `DPG0` through `DPG3`: display pattern generator controls, including enable, mode, dynamic range, bit depth, dimensions, colors, segment offsets, and double-buffer pending state.
- `FMT0` through `FMT3`: formatter controls for clamp ranges, dynamic expansion, pixel encoding, chroma subsampling, dithering/truncation/FRC settings, dither seeds, 4:2:0 memory power, and 4:2:2 edge handling.
- `OPPBUF0` through `OPPBUF3`: output pixel processor buffer dimensions, segmentation, overlap, pixel repetition, 3D dummy data, and padding controls.
- `OPP_PIPE0` through `OPP_PIPE3`: OPP pipe clock enable/status and digital bypass fields.
- `OPP_PIPE_CRC0` through `OPP_PIPE_CRC3`: pipe CRC control, mask, and result fields.
- `DSCRM0` through `DSCRM2`: DSC forward configuration, source selection, double-buffer pending, and enable-status fields.
- `OPP_TOP`: top-level OPP clock and ABM PWM mux selection.
- `DC_PERFMON16`: performance counter control, state, interrupt/status/ack, high/low counter value, and run/stop selection fields.
- `ODM0` through `ODM3`: OPTC input segmentation, DSC data format, bytes-per-pixel, slice/segment width, input clock, memory config, spare register, and underflow interrupt/status handling.
- `OTG0`: timing generator fields for horizontal/vertical totals, blanking, sync, dynamic refresh total control, trigger controls, flow control, stereo/interlace state, snapshots, update locks, vertical interrupts, status counters, and CRC control. The chunk ends mid-definition in `OTG0_OTG_CRC_CNTL`.

Dependencies are purely preprocessor-level: consumers must combine these macros with register address definitions from companion ASIC register headers and with AMD display helper macros that likely apply `FIELD << __SHIFT` masked by `__MASK`. No functions, structs, or includes are visible in this chunk.

Integration role: this header is ABI/binary-tooling relevant because these constants define the bit layout used for hardware MMIO programming. A wrong shift or mask would directly write incorrect hardware state, affecting display timing, CRC validation, dithering, DSC/ODM routing, backlight behavior, interrupts, or performance monitoring.

Risks and caveats:

- The chunk begins in the middle of a prior define and ends mid-register group, so file guards, includes, generation provenance, and complete `OTG0_OTG_CRC_CNTL` definitions are not visible.
- Many blocks are repeated per instance with only numeric prefixes changed. Copy-generation errors would be hard to spot manually but high impact.
- Several fields use bit 31 as lock, clear, pending, or status bits; callers must respect write-one-clear and lock semantics where applicable.
- Full-width masks like `0xFFFFFFFFL` and high-bit masks like `0x80000000L` depend on unsigned-safe use in consuming code.
- Double-buffer pending/update fields appear throughout; programming order matters, but sequencing rules are not expressed in this header.

Study notes: read this as a hardware schema, not application logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Related per-pipe blocks share layouts across indices, which helps compare expected symmetry. The most useful way to understand usage is to trace consumers of specific prefixes such as `FMT0_FMT_BIT_DEPTH_CONTROL`, `OTG0_OTG_DOUBLE_BUFFER_CONTROL`, `ODM0_OPTC_DATA_SOURCE_SELECT`, and `ABM*_DC_ABM1_*` in driver code.
