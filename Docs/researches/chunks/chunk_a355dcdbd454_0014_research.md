# Chunk Research: chunk_a355dcdbd454_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 32550-34977

## Scope

This chunk is a generated AMD DCN 3.1.6 register field-mask header slice. It contains preprocessor constants only: 2,163 `#define` entries in the requested range, split into 1,091 `__SHIFT` constants and 1,072 `_MASK` constants. There are no C functions, structs, enums, variables, or executable statements.

The chunk starts mid-register at the tail of `OTG3_OTG_H_SYNC_A_CNTL`, covers the remaining `OTG3` timing-generator fields, then moves through OPTC misc, DC perfmon instance 17, HPD0-HPD4, DP0, and the beginning of DIG0/HDMI field definitions. It ends mid-register in `DIG0_HDMI_GENERIC_PACKET_CONTROL5`.

## APIs And Exported Macro Surface

The API surface is the macro namespace used by DCN 3.1.6 display code after including this file with `dcn_3_1_6_offset.h`. Each register field is represented by generated constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

Major exported groups in this chunk are:

- `OTG3_*` timing-generator fields for vertical totals, sync and blank positions, triggers, force-count, flow control, stereo/interlace, status counters, snapshots, interrupts, update locks, vertical interrupts, CRC windows/results, static-screen detection, 3D structure, global sync/update, DRR, DSC start position, pipe update status, and spare register.
- Shared OPTC misc fields for `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON17_*` fields for performance counter control, counter state, perfmon state, interrupt/ack status, and value readback.
- `HPD0_*` through `HPD4_*` hot-plug-detect fields for interrupt status/control, connection timers, fast training delay enables, and toggle filtering.
- `DP0_*` DisplayPort fields for link/video stream state, pixel format, MSA metadata, DPHY training/scrambling/CRC/FEC, secondary-data packet control, MST/MSE allocation/status, MSO/DSC, metadata transmission, ALPM, GSP8-GSP11, and double-buffer state.
- `DIG0_*` digital frontend, output CRC/test-pattern/FIFO, HDMI metadata/control/status/audio/ACR/VBI/infoframe, generic packet send/continuous/line-reference/update-lock, and immediate-send fields through generic packet 4 pending masks.

These macros are normally consumed through helper macros such as `REG()`, `FD_MASK()`, `FD_SHIFT()`, `SF()`, and register/field table initializers rather than by spelling every generated constant directly.

## Control Flow

There is no runtime control flow inside this chunk. Its effective behavior is compile-time macro expansion:

1. DCN316 implementation files include `dcn_3_1_6_offset.h` for register addresses and this header for bit layouts.
2. Register-list and field-list macros concatenate symbolic register and field names.
3. The preprocessor resolves those names to the `__SHIFT` and `_MASK` constants in this file.
4. Runtime MMIO helpers use the resulting constants to read, write, mask, shift, poll, or acknowledge hardware register fields.

The runtime operations enabled by these fields include timing-generator programming, vblank/vline interrupt control, CRC capture, hotplug detection, DisplayPort link and secondary packet programming, MST/MSO allocation, DSC metadata setup, and HDMI packet transmission. This chunk supplies only bit encodings; policy and sequencing live in the display driver sources.

## State Represented

The constants describe hardware state rather than software-owned state. Notable state families are:

- OTG timing and synchronization: vertical total/min/max/mid, blank and sync coordinates, master enable, interlace/stereo state, update locks, global swap lock windows, master update lock, vstartup/vupdate/vready status, DRR events, and DSC start coordinates.
- OTG events and diagnostics: TRIGA/TRIGB occurrence/clear bits, force-count-now state, nominal-vsync and vertical interrupt status, snapshot state, CRC enable/mode/window/data fields, static-screen state, and pipe-update pending flags.
- OPTC and ODM state: DWB/GSL source selection, test clock and clock gate controls, ODM memory power force/disable modes, and memory slice power status.
- Perfmon state: event select, counted value type, increment/run modes, active/off/int bits, eight packed counter states, counter-off interrupt ack/status, run-enable start/stop selectors, and low/high value readbacks.
- HPD state: raw and delayed sense, HPD/RX interrupt status and ack bits, polarity/enable bits, connection and RX timers, fast-train delays, AUX transmit enable, and connect/disconnect filter delays for HPD instances 0-4.
- DP0 link/video state: link training complete/status, embedded-panel mode, pixel encoding/depth/combine, stream enable/deferred disable/status, FIFO overflow and TU overflow, M/N generation, link framing, DPHY FEC/scrambler/training/CRC/PRBS/test symbols, audio N/M values, timestamp/packet counters, MST slot allocation, MSA timing, MSO stream controls, DSC mode/slice width, ALPM, and secondary-data/GSP controls.
- DIG0/HDMI state: frontend enable/depth/sync path, output CRC controls/results, generated test/random patterns, FIFO level/overflow, HDMI metadata and packet controls, audio/ACR/VBI/infoframe sending, and generic packet transmission state.

## Dependencies

This chunk depends on the broader generated header contract:

- The file-level include guard `_dcn_3_1_6_SH_MASK_HEADER` is declared near the top of the file outside this chunk.
- Matching register offsets and base-index macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; masks in this chunk are useful only when paired with those offsets.
- Direct include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`.
- `dmub_dcn316.c` builds `dmub_srv_dcn316_regs` by expanding DCN31 register and field lists through `FD_MASK()` and `FD_SHIFT()`, so generated macro names must remain stable even when usage is hidden behind token concatenation.
- DCN resource construction, stream encoder creation, GPIO/HPD handling, IRQ helpers, and DP/HDMI encoder code in other files rely on the symbolic register model provided by this header plus shared DCN register helpers.

## Risks And Edge Cases

The main risk is silent register-definition drift. A wrong shift or mask can compile cleanly while programming the wrong hardware bit. This is especially risky for status/ack/clear fields such as `*_ACK`, `*_CLEAR`, `*_INT_STATUS`, `*_OCCURRED`, and `*_PENDING`, where access semantics are not encoded in the macro name alone.

The chunk contains highly repetitive generated sections. HPD0-HPD4 share almost identical layouts, and DP secondary packet/GSP controls pack repeated per-packet fields into adjacent bit groups. Copy-generation errors can be hard to distinguish from intentional hardware differences.

Several macro names intentionally contain repeated words because the field name itself ends in `MASK`, for example `PERFCOUNTER_OFF_MASK_MASK` or `DP_SEC_GSP*_SEND_PENDING_MASK`. Consumers must use the exact generated identifiers.

Some fields are packed to the top bit or full register width, such as `0x80000000L` or `0xFFFFFFFFL`. Callers must use unsigned-width-safe operations when composing values; this header does not provide type wrappers.

## Unresolved Cross-Chunk References

The previous chunk contains the beginning of `OTG3_OTG_H_SYNC_A_CNTL`; this chunk starts only with `OTG_COMP_SYNC_A_EN`, `OTG_H_SYNC_A_CUTOFF`, and the masks for that register. A whole-register summary must merge the prior chunk's fields with these tail definitions.

The next chunk continues `DIG0_HDMI_GENERIC_PACKET_CONTROL5` with immediate-send masks for HDMI generic packets 5-14, then proceeds into additional HDMI generic packet line/control registers. This chunk should not be treated as a complete HDMI generic-packet surface by itself.

The file has 26 chunks for `dcn_3_1_6_sh_mask.h`; this is chunk 14. Whole-file interpretation needs earlier audio, HUBP/DPP/OPP, OTG0-OTG2, and earlier OTG3 definitions plus later DIG/PHY/AUX and subsequent register blocks.

Field-level runtime consumers are partly obscured by generated macro tables and token concatenation. A complete usage map requires analyzing the matching offset header, DCN316 resource tables, common DCN encoder/OTG/HPD helpers, and DMUB DCN31 field lists outside this chunk.
