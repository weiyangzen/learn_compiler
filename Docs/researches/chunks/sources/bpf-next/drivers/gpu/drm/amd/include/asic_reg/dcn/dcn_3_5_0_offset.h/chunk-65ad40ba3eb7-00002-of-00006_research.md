## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial chunk of an AMD DCN 3.5 register-offset header. It is almost entirely C preprocessor data: `#define reg... 0x...` plus paired `#define reg..._BASE_IDX 2` constants. The visible content maps display hardware register names to numeric offsets for DC hub, VM, HUBP/HUBPREQ/HUBPRET, cursor, DPP, scaler, color, and perfmon blocks.

Purpose: provide compile-time register identifiers for low-level AMDGPU display code. These constants are hardware-interface data, not executable logic. They likely feed register access macros/tables elsewhere, where `regFOO` gives the register offset and `regFOO_BASE_IDX` selects a register base/index group. In this chunk every visible `_BASE_IDX` is `2`.

Important visible groups:
- `DCHUBBUB_*`: hubbub arbitration, QoS, DRAM state, self-refresh watermarks A-D, MALL, timeout, clock, soft reset, status, global timer, surface-check addresses, VTG controls, debug, and perfmon 6.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: repeated VM context control and page table base/start/end address registers, followed by default address and VM fault control/status/address registers.
- `HUBP0`-`HUBP3`: surface config, tiling, viewport, request size, hubp control/clock, VMPG/MALL config/status, debug, and per-HUBP perfmon blocks 7-10.
- `HUBPREQ0`-`HUBPREQ3`: pitch, VMID, primary/secondary surface and metadata addresses, flip control, in-use/earliest-in-use tracking, TTU/QoS controls, VM aperture/TLB controls, prefetch/vblank/flip/nominal timing parameters, cursor settings, p-state forcing, memory power, and status registers.
- `HUBPRET0`-`HUBPRET3`: read-line controls/status, interrupt, and memory power controls.
- `CURSOR0_0`-`CURSOR0_3`: cursor control, address, size, position, hot spot, stereo, memory power, and DMDATA registers.
- `DPP_TOP0`-`DPP_TOP2` visible partially: DPP control, soft reset, CRC, host read control.
- `CNVC_CFG0`-`CNVC_CFG2` visible partially: pixel format, format control, FP bias/scale, color keying, alpha LUT, pre-CSC matrices, degamma/realpha.
- `DSCL0`-`DSCL1`: scaler coefficient RAM, scale ratios/init, black color, update/autocal, overscan, blanking, recout/MPC size, line buffer, memory power, output buffer.
- `CM0`-`CM1`: post-CSC, gamut remap matrices, bias, gamma correction LUT and RAM A/B region/start/end/slope/offset controls, HDR multiplier, memory power, dealpha, debug.
- `DC_PERFMON6`-`DC_PERFMON12`: repeated perf counter control/state/current/hi/low registers.

Dependencies are only the C preprocessor and consumers that know these macro names. This chunk contains no includes, structs, functions, or conditionals. The address-block comments are the main organization metadata, with visible base-address annotations such as `0x0`, `0x370`, `0x6e0`, `0xa50`, and DPP/perfmon-specific bases.

Integration role: this is hardware ABI data for the AMD display driver. Any code that programs DCN 3.5 display hardware depends on these offsets matching the ASIC register map exactly. The repeated per-pipe/per-plane patterns let higher-level code address equivalent registers across HUBP/DPP instances by using instance-specific macro names.

Risks:
- Offsets are brittle hardware contracts; a single wrong hex value can make register programming target the wrong hardware field.
- The chunk begins mid-file, so include guards, generation provenance, and earlier register ranges are not visible.
- Repeated blocks are easy to edit incorrectly by hand; instance strides look regular in places but should not be assumed without the generator/source spec.
- `_BASE_IDX` being uniformly `2` is important visible configuration; changing it would affect how register base selection resolves.

Study notes: treat this file as generated register-map source. Read it by address block, not linearly. Notice naming structure: `reg<INSTANCE>_<BLOCK>_<REGISTER>` plus `BASE_IDX`. For compiler/tooling study, this is a good example of macro-heavy hardware-interface source where semantic meaning is encoded in identifiers and comments rather than types or functions.
