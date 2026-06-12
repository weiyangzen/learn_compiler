# Chunk Research: chunk_61e382535de5_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 7160-9806

## Scope

This chunk is a generated-style slice of the DCN 2.1 shift/mask register header. It exports preprocessor constants for bit positions and bit masks inside AMD display-controller registers. There are no functions, structs, enums, variables, preprocessor conditionals, or executable statements in this range.

The range contains 2,056 `#define` lines: 1,030 `__SHIFT` macros and 1,026 `_MASK` macros. The mismatch is caused by chunk boundaries: the first visible line is a mask belonging to `AZF0STREAM7_AZALIA_STREAM_INDEX` whose shift definitions are before this range, and the last visible block starts `DC_PERFMON7_PERFCOUNTER_CNTL` but its remaining masks continue after this range.

The chunk begins at the tail of the Azalia stream 7 register fields, covers Azalia audio clocking, perfmon, endpoint, controller, root, stream, and input-endpoint fields, then covers DCHUBBUB memory/VM/arbitration/perf fields, HUBP0/HUBPREQ0/HUBPRET0 display pipe request/return fields, cursor 0 fields, and ends inside the first HUBP DC perfmon 7 register.

## APIs And Data Defined

The public API surface is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit shift for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.
- Consumers combine these macros with the matching register offset macros from `dcn_2_1_0_offset.h` and AMD display register helpers to read, modify, and write hardware fields.

Major register families visible in this chunk:

- Azalia/HDA display audio: tail of `AZF0STREAM7`, `AZ_CLOCK_CNTL`, `DC_PERFMON5`, codec endpoints 0-7, `AZALIA_CONTROLLER_*`, audio DTO, SOCCLK control, DMA controls, RIRB/CORB controls, payload capabilities, output-stream arbiter, CRC0/CRC1 controls/results, memory power control/status, root/function parameters and controls, audio port connectivity, GTC group offsets, streams 8-15, and input endpoints 0-7.
- DCHUBBUB SDPIF and VM location setup: SDPIF request/response/credit status and controls, physical PDE/PTE request selection, force-IO status capture, framebuffer/AGP/HBM aperture location fields, pipe security levels, SDPIF memory power, and SDPIF configuration.
- DCHUBBUB return path and core hubbub: DCC config constants for paths 0-7, return-path memory power, DCHUBBUB CRC controls/values, arbitration outstanding/saturation/QoS/DRAM-state controls, watermark sets A-D, global timer, surface-checker addresses, VTG0-3 control, soft reset, clock/DCFCLK gating, latency/performance measurement, timeout detection/interrupts, debug index/data, fractional urgent bandwidth fields, host-VM arbitration, and `FMON_CTRL`.
- `DC_PERFMON6`: perf-counter control, counted value type, hardware stop/cntoff selectors, per-counter state bits, perfmon state/report-count/cntoff interrupt controls, interrupt status/ack fields, and low/high counter value readout.
- DCHUBBUB VMRQ interface: VM contexts 0-15, each with page-table depth/block-size plus 64-bit base/start/end logical page fields split into high/low registers; default address fields; VM fault control/status and fault-address fields.
- HUBP0 surface/config block: surface pixel format, rotation, mirroring, address/tiling config, primary/secondary luma/chroma viewport start/dimensions, request-size configuration, HUBP control/status/timeout/underflow fields, HUBP clock gating/status, VMPG config, HUBPREQ debug, and measure-window controls for DCFCLK/DPPCLK.
- HUBPREQ0 request block: surface pitch, VMID, primary/secondary luma/chroma surface and meta-surface addresses, surface control including TMZ/DCC fields, flip controls and interrupts, surface-in-use/earliest-in-use readbacks, expansion mode, TTU/QoS watermark/control fields, L1 TLB/system aperture controls, blank/destination/prefetch/vblank/flip/nominal delivery timing parameters, cursor delivery settings, ref-to-pixel frequency, request memory power control/status, and later VM/chroma flip/vblank timing parameters.
- HUBPRET0 return/timing block: underflow/blank/read-line/pending-vready control, memory power control/status, read-line window controls, vblank/read-line interrupt mask/type/clear/status fields, read-line value/snapshot, and read-line status.
- Cursor 0 block: cursor enable/mode/magnify/TMZ/snoop/system/pitch/line-chunk/perfmon fields, surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address/security, DMDATA control/QoS/status/software/data fields.
- Start of `DC_PERFMON7_PERFCOUNTER_CNTL`: visible shifts and masks through `PERFCOUNTER_CNTL_SEL`; subsequent `DC_PERFMON7` registers continue after the chunk.

## Control Flow

There is no runtime control flow in this chunk. The source order is a hardware register-map order grouped by `addressBlock` comments:

1. Finish the prior `AZF0STREAM7` stream-data field.
2. Define Azalia clocking, perfmon 5, codec endpoint, controller/root/stream/input-endpoint fields.
3. Define DCHUBBUB SDPIF, return-path, hubbub, perfmon 6, and VMRQ/VM fields.
4. Define pipe-0 HUBP/HUBPREQ/HUBPRET and cursor-0 fields.
5. Start the pipe-0 HUBP perfmon 7 field definitions.

Runtime sequencing, polling, locking, write-one-to-clear behavior, and field value encoding are all determined by consumer driver code and hardware documentation. This header only supplies bit positions and masks.

## State And Data Effects

This chunk has no direct side effects. It does not allocate memory, read or write MMIO registers, mutate driver state, or synchronize with hardware.

The constants indirectly affect hardware state when included by DCN 2.1 display code. Misdefined fields in this range would impact:

- HDA/Azalia audio routing, stream register indirection, audio DMA, CRC validation, codec power/reset/sync controls, and audio endpoint data access.
- Display memory hub behavior, including SDPIF credit/error handling, VM aperture programming, HBM/AGP/framebuffer address ranges, DCC return path, watermark programming, memory power gating, soft resets, clock gating, timeout detection, and perf/CRC/debug readouts.
- VM translation and fault handling for up to 16 display VM contexts.
- HUBP0 surface fetch setup, tiling/addressing, viewport sizing, request chunking, VM/PTE/meta request timing, flip timing, vblank timing, TTU/QoS behavior, underflow/timeout reporting, and return-path line interrupts.
- Cursor image placement, cursor memory addressing/security attributes, and DMDATA delivery/status.

Because these are field macros, their correctness depends on staying synchronized with the matching `mm<REGISTER>` offsets and `_BASE_IDX` values in `dcn_2_1_0_offset.h`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` supplies the corresponding register address macros. The shift/mask macros here are not useful for MMIO access without the matching offsets.
- DCN 2.1 display code includes both the offset and shift/mask headers in `display/dc/resource/dcn21/dcn21_resource.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, `display/dc/gpio/dcn21/hw_factory_dcn21.c`, `display/dc/gpio/dcn21/hw_translate_dcn21.c`, and `display/dmub/src/dmub_dcn21.c`.
- AMD display register helper macros and generated register descriptor tables consume the naming convention to perform field updates.
- Hardware register database generation is an external dependency. The local source shows generated field names, shifts, and masks, but does not independently prove that they match DCN 2.1 silicon documentation.
- Nearby DCN ASIC-family headers define similar macro names with family-specific differences. Translation units must include the correct ASIC header set to avoid using the wrong bit layout.

## Risks And Invariants

- Boundary risk: line 7160 contains only `AZF0STREAM7_AZALIA_STREAM_INDEX__AZALIA_STREAM_REG_WRITE_EN_MASK`; the matching shift and index mask definitions are just before this chunk.
- Boundary risk: line 9806 ends inside `DC_PERFMON7_PERFCOUNTER_CNTL`; later `DC_PERFMON7` registers and fields are outside this chunk.
- The important generated-header invariant is one shift plus one mask per field. Within a whole register block this should be paired, but the requested range has cross-chunk pairs.
- Several fields are write/control/status/clear/ack fields sharing one register, such as Azalia CRC controls, DCHUBBUB timeout interrupt status, HUBPREQ flip interrupts, HUBPRET read-line interrupts, and DMDATA underflow clear. Consumers must use the correct write semantics; masks alone do not encode side effects.
- Repeated VM-context and surface/TTU/timing blocks are highly regular. Generation or manual-edit errors can be hard to spot because instance numbers and luma/chroma suffixes are the main differences.
- Address fields are frequently split into high/low registers with narrow high masks. Incorrect field width assumptions can truncate addresses or fault-address reports.
- Clock, reset, memory-power, TMZ/security, VM fault, and QoS/watermark fields have high blast radius: a wrong mask can disable a block, corrupt display fetch timing, misreport faults, or break protected content/security attributes.
- Macro names live in the global preprocessor namespace after inclusion. Mixing incompatible DCN/DCE shift-mask headers in a single translation unit can create redefinition hazards or select semantically wrong fields.

## Unresolved Cross-Chunk References

- The complete `AZF0STREAM7_AZALIA_STREAM_INDEX` field set starts before line 7160.
- Earlier Azalia stream blocks 0-6 are before this chunk; this chunk only has stream 7 tail plus streams 8-15.
- Later pipe instances for HUBP/HUBPREQ/HUBPRET/CURSOR are not visible here; this chunk covers pipe/cursor instance 0 only.
- `DC_PERFMON7_PERFCOUNTER_CNTL2`, `DC_PERFMON7_PERFCOUNTER_STATE`, and the rest of perfmon 7 continue after line 9806.
- File-level include guard, license header, earlier register families, later register families, and final `#endif` are outside this chunk.
- Actual legal values for fields such as pixel format, tiling mode, TTU mode, QoS levels, VM page-table depth/block size, audio format fields, and interrupt type are not defined here; those encodings must be resolved from driver code, enums, or hardware documentation in other chunks/files.
