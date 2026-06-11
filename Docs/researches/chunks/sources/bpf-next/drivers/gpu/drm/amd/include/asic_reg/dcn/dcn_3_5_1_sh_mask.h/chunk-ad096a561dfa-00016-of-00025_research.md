## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines `#define` constants for hardware register field shifts and masks, using the repeated naming convention:

`<BLOCK/INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<...>_MASK`

The visible portion covers display/audio/output blocks for instance `4` plus DCIO/GPIO/UNIPHY fields.

Important symbol groups:

- `AFMT4_*`: audio formatter fields for HDMI/DP audio infoframes, IEC 60958 channel status, audio CRC, test ramps, FIFO/status/control, source selection, and memory power control.
- `DME4_*`: metadata engine control and memory power state bits.
- `DIG4_*`: digital frontend/backend, HDMI packet generation, generic packets, TMDS control/test patterns, FIFO, CRC, audio clock, and HDMI double-buffer state.
- `DP4_*`: DisplayPort link/video/PHY/security/MST/MSO/ALPM/GSP controls, including link training status, pixel format, MSA timing, SDP packet enable bits, DPHY CRC/PRBS/scrambler controls, MSE slot allocation, DSC mode, and AUX-less ALPM timing/status.
- `DCIO_*`, `DC_REF_CLK_CNTL`, `DC_PINSTRAPS`, `INTERCEPT_STATE`: display IO clocking, soft reset, pattern generation, pinstrap, intercept, and genlock/swaplock pad controls.
- `UNIPHYA/B/C/D/E_*`: lane inversion and channel crossbar source masks for PHY routing.
- `DC_GPIO_*`: GPIO/DDC/AUX/HPD/genlock/power-sequencer pad masks, data, enable, output, pull/receive, drive strength, and AUX electrical tuning fields.

There are no functions, structs, includes, or executable logic in this chunk. Its dependency surface is the C preprocessor and whatever driver code includes this header to perform register read/modify/write operations. The macros are ABI/binary-tooling relevant because the numeric masks and shifts encode the hardware register layout; consumers must combine them exactly with register addresses from companion headers or tables.

Integration role: this file likely acts as the field-definition companion for DCN 3.5.1 display register programming. Driver code can use these constants to pack/unpack 32-bit MMIO register values for HDMI, DP, audio formatter, PHY, GPIO, and DCIO control paths.

Risks:

- Manual edits are high risk: a wrong shift or mask silently programs the wrong hardware bit.
- Some fields use repeated names such as `*_MASK_MASK` where the field itself is named `MASK`; tooling must not “clean up” these names.
- Multi-bit masks require values to be shifted and bounded correctly before ORing into registers.
- Status/ack/pending fields are adjacent in many registers; confusing write-one-to-clear style fields with status fields would cause hardware state bugs.
- The chunk starts and ends mid-file, so guard macros, include structure, and later definitions are not visible.

Study notes: read this as data, not logic. The useful map is by prefix: `AFMT4` for audio formatting, `DIG4` for digital output/HDMI/TMDS, `DP4` for DisplayPort stream/link/secondary data packets, `DCIO`/`UNIPHY` for IO/PHY routing, and `DC_GPIO` for pad-level controls.
