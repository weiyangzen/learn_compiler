# Chunk Research: chunk_129e6cc634b5_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 7227-9868

## Scope

This chunk is a generated DCN 3.0.1 register shift/mask header segment. It does not define functions, structs, or executable logic; it exports preprocessor constants that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for memory-mapped display, audio, hub, cursor, and performance-monitor registers. Consumers combine these definitions with register-address macros from companion `*_d.h` headers and register access helpers in AMD display/DMUB code.

## API Surface

The visible API is a flat macro namespace. Each register field normally has two exported constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: mask for preserving or extracting the field.

Major macro groups in this line range:

- `DC_PERFMON4_*`: tail of display performance monitor 4 definitions, including `PERFMON_STATE`, report count, counter-off interrupt enable/status/ack, counter value high/low, and read selection.
- `AZF0ENDPOINT0..7_*`: HDA/Azalia function 0 output endpoint indirect register index/data fields, each exposing endpoint register index and data masks.
- `AZALIA_*`: controller-level audio clock gating, DTO phase/module/control, SOCCLK wake, DMA snoop/isochronous mode, RIRB/CORB/BDL controls, cyclic-buffer sync, global capabilities, output/input payload capability, CRC controls/results, and audio memory power state controls.
- `AZALIA_F0_CODEC_*`, `CC_RCU_DC_AUDIO_*`, `REG_DC_AUDIO_*`: codec root parameters, channel count, resync FIFO, supported formats/rates/power states, function power/reset/response controls, port connectivity overrides, and GTC group offsets.
- `AZF0STREAM8..15_*`: stream indirect register index/data fields, including `AZALIA_STREAM_REG_WRITE_EN`.
- `AZF0INPUTENDPOINT0..6` and following input endpoint macros: input endpoint indirect register index/data fields begin in this chunk and continue across the range.
- `DCHUBBUB_*`: display hub/buffer arbitration, watermark, self-refresh, DRAM clock change, timeout, global timer, soft reset, clock control, latency/performance measurement, VM fault, host VM, and test debug fields.
- `SURFACE_CHECK0..3_*`: surface checker address low/high fields and in-use status bits.
- `VTG0..3_CONTROL`: vertical timing generator enable and initial counter fields.
- `FMON_CTRL` and `FMON_CTRL_1`: fabric/flow monitor controls, filters, UID filters, urgent thresholds, mode/state, and SOF selection.
- `DC_PERFMON5_*`: DCHUBBUB-scoped performance monitor definitions with the same broad counter-control/state/value pattern as other DC perfmon blocks.
- `DCN_VM_*`: VM context fault default address, protection fault controls, fault status, and fault address fields.
- `HUBP0_*`: first HUBP pipe surface configuration and request-side fields, including pixel format, rotation/mirroring/alpha-plane enable, address/tiling config, primary/secondary viewport start/dimensions, request-size config, blank/disable/timeout/underflow controls, clock gating/status, VMPG config, debug, and measurement window controls.
- `HUBPREQ0_*`: HUBP request-side surface pitch, VMID, primary/secondary surface and metadata addresses, TMZ/DCC surface control, flip control/status/interrupts, surface-in-use tracking, expansion mode, delivery/urgent timing parameters, cursor request settings, memory power control/status, and vblank/flip VM/PTE/meta timing.
- `HUBPRET0_*`: return-side DET/crossbar and memory-power controls, read-line controls, read-line interrupt/status fields.
- `CURSOR0_0_*`: pipe 0 cursor enable, mode, address, size, position, hot spot, stereo, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON6_*`: beginning of HUBP0 performance monitor definitions; this chunk ends in the middle of `DC_PERFMON6_PERFMON_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The control flow is indirect and occurs in consumers that:

1. Select a register address from a companion register-address header.
2. Use the matching `__SHIFT` and `_MASK` constants here to pack field values into a register word or extract status from a readback word.
3. Write or read the register through AMD display register helpers.

Field naming implies hardware sequencing requirements, but those sequences are not implemented here. Examples visible in the chunk include watermark change request/status fields, surface flip pending/interrupt fields, HUBP blank/disable/underflow clear fields, performance monitor start/stop selectors, memory power force/status fields, and VM fault clear/status fields.

## State Model

This header stores no software state. It describes hardware state surfaces:

- Performance monitor state: `PERFMON_STATE`, counter state selectors, counter active bits, counted value high/low fields, interrupt status/ack bits.
- Audio/Azalia state: endpoint and stream indirect windows, DTO configuration, DMA cacheability/isochronous policy, CRC complete/result registers, codec function power state, reset, and memory power state.
- DCHUBBUB global state: arbitration watermarks, self-refresh and DRAM clock change thresholds, timeout status/interrupts, soft reset, clock gating, global timer, host VM arbitration, and VM fault status/address.
- HUBP/HUBPREQ/HUBPRET pipe 0 state: surface format, tiling, viewport geometry, request chunk sizing, VMID, surface/meta addresses, flip locks and pending status, in-use tracking, blank/disable/underflow status, clock gating status, read-line status, and memory power status.
- Cursor state: cursor image address, geometry, hot spot, stereo offset, memory power, and DMDATA payload/QoS/underflow status.

Many status/clear pairs are represented only as bit definitions. Whether a bit is read-only, write-one-to-clear, or latched must be determined from hardware docs or calling code; this chunk only gives bit layout.

## Dependencies

Visible dependencies are compile-time and naming-contract based:

- Companion DCN 3.0.1 register address definitions, likely `dcn_3_0_1_d.h`, provide the `mm...` register addresses that pair with these shift/mask macros.
- AMD display register helper macros/functions, such as register update/read helpers in `drivers/gpu/drm/amd/display`, consume these constants through register tables.
- DMUB DCN 3.0.1 code includes this header (`dmub_dcn301.c` references `dcn/dcn_3_0_1_sh_mask.h`), so this macro set is part of the DCN301 firmware-service register contract.
- Similar definitions exist in other DCN generation headers. Cross-generation reuse depends on exact field compatibility, not just similar names.

No external libraries or runtime symbols are declared in the chunk.

## Risks

- Bit layout correctness is critical. A single wrong mask or shift can cause incorrect MMIO writes, affecting display scanout, audio, power management, VM fault handling, or interrupt behavior.
- The macros are untyped. Callers can pass values wider than the mask unless helper macros sanitize them; overflow may clobber adjacent fields.
- Register names repeat by instance (`HUBP0`, later `HUBP1+`; `DC_PERFMON4/5/6`; stream/endpoint indices). Copy/paste or table-generation errors can silently wire one instance to another.
- Several fields have side effects by name: reset, clear, ack, request, interrupt enable/status, memory power force/disable, clock gating disable, flip locks, and VM fault controls. Incorrect use can hang display updates, mask real faults, or create power-state races.
- This chunk starts and ends mid-logical sections. `DC_PERFMON4` begins before the requested range, and `DC_PERFMON6` continues after it, so a merged report must avoid treating this chunk as a complete file-level API.
- Some masks use broad full-register fields (`0xFFFFFFFFL`) and high-bit fields (`0x80000000L`), so signedness and literal width assumptions in consumers matter on nonstandard compile contexts, even though the Linux kernel's C environment normally handles these constants as intended.

## Unresolved Cross-Chunk References

- The start of `DC_PERFMON4` is before line 7227; this chunk only contains the trailing perfmon control/value macros.
- `AZF0INPUTENDPOINT` definitions appear to continue through endpoint 7 and possibly beyond within or around this chunk; adjacent chunks should confirm complete endpoint coverage.
- DCHUBBUB arbitration definitions begin before the visible `DCHUBBUB_ARB_HOSTVM_CNTL` continuation and include watermark families A-D. The earlier part of the DCHUBBUB block is needed for a complete arbitration/watermark map.
- `DC_PERFMON6_PERFMON_CNTL` continues after line 9868, so the HUBP0 perfmon section is incomplete here.
- Repeated HUBP instance patterns continue after this range (`HUBP1`, `HUBP2`, and later instances are visible outside the chunk). Whole-file synthesis should compare instance parity and note any intentional per-instance differences.
- Register addresses, reset defaults, access permissions, and enumerated field meanings are not in this `*_sh_mask.h` chunk; they must be resolved from companion address headers, hardware documentation, or consumer code.
