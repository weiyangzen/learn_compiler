# Chunk Research: chunk_9b0fea0ea193_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 4916-7584

## Scope

This chunk is a generated-style slice of the DCN 3.2.0 register shift/mask header. It defines preprocessor constants for bit positions and bit masks, not executable code. There are no functions, structs, enums, storage objects, conditionals, or include-guard transitions in the requested range.

The range contains 2,669 source lines and 2,053 visible `#define` lines. Most macros follow the generated field convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field.

The chunk begins inside `MMHUBBUB_WARMUP_CONTROL_STATUS`, continues through MMHUBBUB/WBIF/VGA tail fields, covers HDA/Azalia audio controller and codec blocks, DCHUBBUB arbitration/VM/return-path blocks, the first HUBP/HUBPREQ instance, and ends inside `HUBPRET0_HUBPRET_READ_LINE_STATUS`.

## APIs And Data Defined

This header exports macro constants used by DCN 3.2 display code to pack, unpack, program, poll, and clear hardware register fields. This chunk defines the bit layout API for these visible register families:

- MMHUBBUB/WBIF/VGA tail fields: warmup base/high/region and VMID fields, `MMHUBBUB_MIN_TTO`, `MMHUBBUB_CTRL`, WBIF watermark change request/ack fields, WBIF outstanding counters, VGA split selection, MMHUBBUB memory power status/control, clock gating, soft reset, DMU interface error status, and client unit IDs.
- HDA/Azalia controller fields: clock gating, audio DTO phase/module, SOCCLK deep-sleep exits, DMA snoop/isochronous controls, RIRB/DP/CORB DMA controls, cyclic-buffer position/sync, global/input/output payload capabilities, output stream arbiter latency controls, input/output CRC control/result pairs, and Azalia memory power control/status.
- HDA/Azalia codec root fields: vendor/device and revision parameters, channel counts, resync FIFO control, supported size/rates and stream formats, power-state capability/control/reset, subsystem ID response bytes, converter synchronization, audio port connectivity overrides, GTC group offsets, and register-backed connectivity overrides.
- Repeated Azalia indexed windows: stream instances `AZF0STREAM0` through `AZF0STREAM15`, output endpoint instances `AZF0ENDPOINT0` through `AZF0ENDPOINT7`, and input endpoint instances `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`. Each stream exposes index/data fields; each endpoint exposes index/data fields.
- DCHUBBUB arbitration fields: outstanding request limits, saturation level, QoS force controls, DRAM self-refresh/p-state force controls, user-retraining controls, watermark sets A-D for data urgency, user retraining, memory trip latency, self-refresh enter/exit, UCLK/FCLK p-state changes, and urgent bandwidth fractions.
- DCHUBBUB global controls: watermark change request/done/interrupt fields, MALL arbitration controls, timeout enable, global timer, surface-check addresses, VTG0-VTG3 controls, soft reset, clock gating, DCFCLK gating delays, latency/performance measurement, vline snapshot, ROB overflow/status, timeout detection/interrupt status, and FMON filtering.
- SDPIF and VM aperture fields: SDPIF status/error/credit/port controls, PRQ error detection, snoop/outstanding request control, host VM security level, forced IO status, frame-buffer/AGP/local-HBM aperture registers, pipe security/noalloc/DMDATA/DCCMETA/cursor/GPUVM security levels, request rate limit, and SDPIF memory power status/control.
- DCHUBBUB return path fields: return-path memory power, CRC control and two CRC result pairs, DCC statistics, compbuf and DET sizing/status, DCHUBBUB memory power modes/status, compbuf reserved space, and debug control.
- DCN VM request interface fields: VM contexts 0-15 each define page-table depth/block size, base address high/low, start logical page high/low, and end logical page high/low fields. The chunk also defines default VM address fields and VM fault control/status/address fields.
- HUBP0 fields: surface format/rotation/mirror/alpha, address and tiling configuration, primary/secondary luma/chroma viewport coordinates and dimensions, request sizing for luma and chroma, HUBP control/status/reset/underflow/timeout fields, HUBP clock gating/status, VMPG, MALL/SubVP controls, measurement windows, and MALL status.
- HUBPREQ0 fields: luma/chroma pitch, VMID, primary/secondary surface and meta-surface addresses, surface control and TMZ/DCC fields, flip control/interrupts, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, VM aperture and L1 TLB controls, blank/destination/prefetch timing, vblank/flip/nominal delivery parameters, cursor settings, memory power, UCLK p-state force, and status registers.
- HUBPRET0 fields: DET buffer and component crossbar control, read/return-path memory power, read-line windows, vblank/read-line interrupt controls, read-line value, and the beginning of read-line status.

## Control Flow

There is no runtime control flow. The only ordering is the generated hardware-register order:

1. Finish an already-open MMHUBBUB warmup/control region.
2. Define HDA/Azalia controller, root, stream, endpoint, and input-endpoint field layouts.
3. Define DCHUBBUB arbitration, SDPIF, return-path, VM request, and fault field layouts.
4. Start the first HUBP/HUBPREQ/HUBPRET instance field layouts.

Runtime sequencing lives in consumers that include this header and combine these masks with the matching register offsets. Typical control flow in consumers will read a register, clear masked bits, shift a value into place, write it back, then poll status or clear interrupt bits when required.

## State And Data Effects

This chunk has no direct state effects. It does not read MMIO, write MMIO, allocate memory, take locks, or mutate driver state.

The constants indirectly affect hardware state wherever consumer code uses them with register access helpers. Important affected state includes:

- Audio DTO, DMA, stream, endpoint, CRC, and memory-power programming for the Azalia/HDA display audio path.
- Display memory hub arbitration state, watermarks, p-state/self-refresh/user-retraining permissions, MALL behavior, clock gating, resets, timeout detection, and performance counters.
- VM address translation state for DCN VM contexts 0-15, including page-table location, aperture limits, default address, and fault reporting.
- HUBP0 surface fetch state: pixel format, tiling, addresses, metadata, viewport, request sizing, TTU timing, flip behavior, VM/TLB controls, cursor request behavior, memory power, and status reporting.
- HUBPRET0 return/read-line interrupt and status state.

Because this is a shift/mask header, correctness depends on pairing each field layout with the correct register offset from the matching DCN 3.2.0 offset header.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` supplies the `mm<REGISTER>` offsets that must match these field layouts.
- DCN 3.2 display and GPU code includes this header directly, including `amdgpu/gmc_v11_0.c`, `display/dmub/src/dmub_dcn32.c`, `display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `display/dc/irq/dcn32/irq_service_dcn32.c`, `display/dc/resource/dcn32/dcn32_resource.c`, `display/dc/gpio/dcn32/hw_translate_dcn32.c`, and `display/dc/gpio/dcn32/hw_factory_dcn32.c`.
- AMD display register helper macros depend on the generated `REG__FIELD_MASK` and `REG__FIELD__SHIFT` naming scheme to build `REG_FIELD` lists and to compose `REG_SET`, `REG_UPDATE`, `REG_GET`, and related register operations.
- The repeated HUBP/HUBPREQ/HUBPRET instance-0 fields are normally used as templates in per-instance register tables; later chunks likely define corresponding instance 1+ field names.
- Similar field names appear across other ASIC-family headers. Consumers must include the ASIC-specific header that matches the selected hardware generation, because same-named fields can differ across DCN versions.
- The authoritative source of these constants is the AMD hardware register database/generator. Local source can show field names and values but not the full semantic contract for reserved values, timing, write-one-to-clear behavior, or programming sequences.

## Risks And Invariants

- Boundary risk: line 4916 is `MMHUBBUB_WARMUP_CONTROL_STATUS__MMHUBBUB_WARMUP_SW_INT_STATUS_MASK`, so this chunk starts after the matching register comment and after several shift/mask definitions for the same register. The complete `MMHUBBUB_WARMUP_CONTROL_STATUS` field set starts before this range.
- Boundary risk: line 7584 is `HUBPRET0_HUBPRET_READ_LINE_STATUS__PIPE_READ_LINE1_INSIDE__SHIFT`, so the mask definitions and remaining read-line status fields continue after this range.
- Shift/mask pairing is a core invariant. Most fields should have one `__SHIFT` and one `_MASK` macro in the same register block, but the first and last register blocks are split by chunk boundaries.
- Some field names themselves include `MASK`, such as `*_WATERMARK_MASK__SHIFT` and interrupt mask fields. Automated parsers must distinguish a field named `...MASK` from the generated `_MASK` suffix.
- Many fields are status, clear, ack, interrupt, force, reset, or power-control bits. Using the right mask with the wrong access semantic can cause stuck interrupts, uncleared error status, unexpected resets, disabled clock gating, incorrect memory power state, or display underflow.
- VM and surface-address fields split addresses across low/high registers. Incorrect shifts, masks, or high/low pairing can program the wrong framebuffer, metadata, page table, or fault address.
- Watermark, TTU, and p-state-related fields affect latency hiding and memory clock transitions. Bad values can produce underflow, excessive p-state blocking, or unstable display fetch behavior.
- Repeated Azalia streams/endpoints and VM contexts differ mostly by index number. Generation or review errors are easy to miss because neighboring macro names are nearly identical.
- HUBP0/HUBPREQ0 fields are instance-specific. Code that assumes instance-0 field names can be blindly reused for later instances depends on matching generated layouts in later chunks.
- Macro namespace is global after inclusion. Combining incompatible ASIC shift/mask headers in one translation unit can cause duplicate definitions or select layouts for the wrong hardware generation.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `MMHUBBUB_WARMUP_CONTROL_STATUS`, including its comment and earlier `MMHUBBUB_WARMUP_EN`, `SW_INT_EN`, `SW_INT_ACK`, and `INC_ADDR` field definitions.
- The following chunk contains the rest of `HUBPRET0_HUBPRET_READ_LINE_STATUS`, starting with `PIPE_READ_LINE1_OUTSIDE__SHIFT` and the corresponding masks, then continues into the `cursor0` address block.
- Earlier source ranges define the file license, include guard, earlier DCN register field blocks, and the field families that lead into the MMHUBBUB/WBIF tail visible here.
- Later source ranges likely define additional HUBP/HUBPREQ/HUBPRET instances, cursor blocks, and the file-level closing `#endif`.
- Correct end-to-end use requires the matching offset header and consumer register tables; this chunk only describes field bit positions and cannot identify register addresses by itself.
- Hardware programming order, required delays, legal enum values, reserved-bit handling, and poll/clear semantics are not encoded in this header slice and must be recovered from driver consumers or hardware documentation.
