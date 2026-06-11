## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated AMD DCN 3.5.1 register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for display HUBP/HUBPREQ/HUBPRET, cursor, DMDATA, and DC perfmon blocks. There is no executable logic here; consumers use these macros to compose or decode MMIO register values.

Important symbol groups visible:
- `HUBP1`, `HUBP2`, `HUBP3`: surface configuration, tiling, viewport start/dimensions, request-size config, HUBP control, clock control, VM page config, and measurement windows.
- `HUBPREQ1`, `HUBPREQ2`, `HUBPREQ3`: pitch, VMID, primary/secondary surface and metadata addresses, surface control, flip control, flip interrupts, in-use tracking, DCN TTU/QoS timing, VM aperture/TLB control, prefetch/vblank/flip/nominal delivery timing, cursor delivery settings, and request-memory power controls.
- `HUBPRET1`, `HUBPRET2`, `HUBPRET3`: return-path/crossbar control, memory power controls/status, read-line windows, read-line status, and vblank/read-line interrupts.
- `CURSOR0_1`, `CURSOR0_2`, `CURSOR0_3`: cursor enable/mode/pitch/TMZ, cursor surface address, size, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA control/status/software data.
- `DC_PERFMON7`, `DC_PERFMON8`: perf counter control, state, perfmon control, counter value interrupt/ack bits, and low/high value access.

The naming convention is consistent: `<block>_<register>__<field>__SHIFT` gives the bit offset, and `<block>_<register>__<field>_MASK` gives the unshifted 32-bit field mask. Many blocks repeat with only the instance number changed, which suggests shared programming paths can be parameterized by register base/instance while reusing field layouts.

Dependencies are implicit C preprocessor usage only. The macros are ABI/binary-tooling relevant because they encode hardware register layout; a wrong mask or shift would directly corrupt MMIO programming. Address fields are split into low 32-bit masks and high 16-bit masks, while VMID often occupies high nibble fields such as `0xF0000000L`.

Risks:
- The chunk begins mid-file and ends mid-definition, so include guards, register address macros, and adjacent fields are not visible.
- These constants should not be hand-edited casually; generated register headers must match the ASIC specification.
- Several control/status fields share registers with clear/ack bits, so read-modify-write users must avoid accidentally clearing status or changing interrupt masks.
- Repeated instance macros invite copy/paste mistakes across `1`, `2`, and `3` variants.

Study notes: read this file as a field-layout companion to register address headers and DCN programming code. When tracing driver behavior, search for the register name prefix first, then verify that callers pair each value with the correct `__SHIFT` and `_MASK` for the same instance.
