# Chunk Research: chunk_3130edd01877_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 4916-7585

## Scope

This chunk is a generated register field header for AMD DCN 3.2.1 display hardware. It contains C preprocessor constants only: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory hub, HDA/Azalia audio, DCHUBBUB, VM request, HUBP0, HUBPREQ0, and the beginning of HUBPRET0 fields. There are no functions, structs, enums, inline helpers, or runtime statements in this line range.

The chunk contains 2053 visible `#define` entries. It starts in the middle of the `MMHUBBUB_WARMUP_CONTROL_STATUS` register, after that register's shift definitions, and ends in the middle of `HUBPRET0_HUBPRET_READ_LINE_STATUS`, before the rest of that register's shifts and masks.

## APIs Defined In This Chunk

The API surface is the macro namespace consumed by AMDGPU display code through register read/modify/write helpers. Each register field normally appears as two macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for packing or unpacking a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

Major register groups visible in this chunk:

- MMHUBBUB and WBIF tail: warmup base/high/region, min TTO, SOCCLK deep sleep mode, SMU watermark change controls, WBIF0 misc/status counters, VGA split, MMHUBBUB memory power, clock gating, soft reset, DMU error status, client unit IDs, and warmup VMID. The first five visible lines are mask-only macros for `MMHUBBUB_WARMUP_CONTROL_STATUS`.
- `dce_dc_hda_azf0controller_dispdec`: Azalia controller clock gating, audio DTO, SOCCLK deep sleep exit controls, DMA snoop/isochronous controls, RIRB/DP/CORB controls, cyclic buffer position/sync, global and stream payload capabilities, CRC controls/results for input and output paths, and Azalia memory power control/status.
- `dce_dc_hda_azf0root_dispdec`: codec root vendor/device and revision IDs, channel count, resync FIFO, function parameters, power state, reset, subsystem ID response bytes, converter synchronization, audio port connectivity overrides, and GTC group offsets.
- `dce_dc_hda_az_misc_dispdec`: Azalia clock gate/test clock controls.
- `dce_dc_hda_azf0stream0_dispdec` through `azf0stream15`: repeated indirect stream register access macros, with `AZALIA_STREAM_REG_INDEX`, `AZALIA_STREAM_REG_WRITE_EN`, and `AZALIA_STREAM_REG_DATA`.
- `dce_dc_hda_azf0endpoint0_dispdec` through `endpoint7`, and `azf0inputendpoint0` through `inputendpoint7`: repeated endpoint and input-endpoint indirect register index/data macros.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, QoS, DRAM self-refresh and p-state force controls, user retraining, watermark sets A-D, MALL controls, timeout enable, global timer, surface checker addresses, VTG0-VTG3 controls, soft reset, clock and DCFCLK controls, performance measurement, vline snapshot, status/error clear fields, timeout interrupt controls, and `FMON_CTRL`.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF status/configuration, VM request physical bits, force-I/O status capture, FB/AGP/HBM aperture registers, per-pipe security/noalloc settings for surface, dmetadata, DCC metadata, cursor, and GPUVM, request rate limit, and SDPIF memory power control/status.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return path memory power, DCHUBBUB CRC selection/results, DCC statistic counters, compbuf and DET sizing, memory power mode/status, compbuf reserved space, and debug DET depth.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: VM context 0-15 page-table depth/block-size controls, page-table base/start/end high/low words, default fault address and attributes, fault control/status, and fault address capture.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: HUBP0 surface pixel format, rotation/mirror/alpha, address and tiling config, primary/secondary luma/chroma viewport start/dimensions, request size, HUBP control/status/underflow/timeout fields, HUBP clock gating/status, VM page config, MALL config/status, and DCFCLK/DPPCLK measurement windows.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: HUBPREQ0 pitch, VMID, primary/secondary surface and meta surface addresses for luma/chroma, surface security/DCC controls, flip controls and flip interrupt status/clear/mask fields, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, VM aperture and L1 TLB controls, blank/prefetch/destination timing, vblank/flip/nominal delivery parameters, cursor settings, request memory power, p-state force, and HUBPREQ status registers.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: beginning of HUBPRET0 return-side controls, including DET buffer base/crossbar selection, DMROB/PIXCDC memory power, read-line controls, read-line interrupt control/status/clear/mask fields, and read-line value. `HUBPRET0_HUBPRET_READ_LINE_STATUS` is incomplete in this chunk.

## Control Flow

There is no direct control flow. The only ordering is declarative:

- Register comments identify the hardware register whose fields follow.
- Address-block comments identify the generated hardware block namespace.
- For each field, users are expected to combine `SHIFT` and `MASK` macros with external register helpers to pack, extract, set, clear, or poll register bits.

Runtime control flow is in consumers outside this file, for example display initialization, watermark programming, VM setup, hub request programming, flip handling, interrupt servicing, clock gating, soft reset, and debug/status polling.

## State And Data Effects

This chunk does not mutate state by itself. It defines constants that authorize external code to mutate or inspect MMIO state. The affected hardware state includes:

- MMHUBBUB/WBIF warmup, watermark, client ID, memory power, clock gate, and reset state.
- Azalia audio DMA, codec, stream, endpoint, CRC, clock, and memory power state.
- DCHUBBUB arbitration watermarks, p-state/self-refresh permissions, MALL use, timeout/error state, CRC/DCC statistic capture, compbuf/DET allocation, and memory power state.
- Display VM aperture, page table, context, fault, and force-I/O status state.
- HUBP0 and HUBPREQ0 surface format/address/pitch/viewport, tiling, VMID, DCC/TMZ, flip, prefetch, TTU/QoS, cursor, p-state, and status state.
- HUBPRET0 read-line interrupt and return-path formatting/power state.

Several macros name write-one-to-clear or write-request style fields, such as `*_CLEAR`, `*_ACK`, `*_REQUEST`, `*_REQ`, `*_SOFT_RESET`, `*_FORCE`, and `*_DIS`. Consumer code must treat those as control side effects rather than ordinary persistent configuration bits.

## Dependencies

This chunk depends on the surrounding generated register header organization:

- Register address macros are not in this chunk; these are field shift/mask definitions only. Consumers need the corresponding `dcn_3_2_1_offset.h` or related generated address headers to identify MMIO offsets.
- Higher-level AMDGPU/DC register helper macros and functions outside this file perform actual masked read/modify/write operations.
- Semantic interpretation of enumerated bit values is outside this chunk. For example, fields such as pixel format, tiling `SW_MODE`, VM page-table depth, MALL mode, p-state change type, security level, and memory power mode expose bit ranges but not the value-to-meaning tables.
- The repeated stream/endpoint/input-endpoint blocks depend on external indexed-register access sequencing: write/select an index field, optionally set a write-enable bit, then access the data register.
- The VM and surface-address macros depend on external address alignment and high/low split rules. This chunk exposes low 32-bit masks and high 4/16/21/24/30-bit masks but not unit scaling.

## Risks And Invariants

- The chunk boundary splits `MMHUBBUB_WARMUP_CONTROL_STATUS`. Its `*_SHIFT` macros are immediately before line 4916, while only masks are visible here. A merged report or consumer audit should join the preceding chunk for this register.
- The chunk boundary also splits `HUBPRET0_HUBPRET_READ_LINE_STATUS`. Only `PIPE_READ_VBLANK` and `PIPE_READ_LINE0_INSIDE` shift macros are visible here; later shift fields and all masks are after line 7585.
- Mask/shift pairs are generated data. A typo, dropped suffix, or stale generated value would cause wrong bit packing and could silently corrupt MMIO programming. The visible pairs mostly follow the invariant that each mask equals the field width shifted by the corresponding shift value.
- Many status/control registers combine enable, status, clear, and mask fields in one word. Read/modify/write users must avoid unintentionally writing clear or acknowledge bits while updating enable fields.
- Address registers are split across low/high words. Consumers must preserve alignment and pair updates correctly, especially for surface, meta surface, page-table, default fault, aperture, AGP, HBM, and force-I/O address fields.
- HUBPREQ0 surface and flip fields are tightly coupled with HUBP0 format/tiling/viewport fields. Programming one group without matching the other can create fetch faults, underflow, stale flip state, or incorrect display composition.
- VM context and fault-control fields expose interrupt enable/clear/status and range/PRQ fault disable bits. Incorrect configuration can hide VM faults or create repeated fault interrupts.
- Power and clock gate fields for MMHUBBUB, Azalia, DCHUBBUB, SDPIF, return path, compbuf, DET, HUBPREQ, and HUBPRET must be coordinated with block activity/status bits. Forcing power down or gating clocks while requests are outstanding risks hangs or timeouts.
- Watermark and p-state fields appear in repeated A-D sets plus change-request/status controls. Consumer code must keep the selected set and request protocol synchronized with the current display configuration.
- Repeated numbered register families are easy to index incorrectly. Stream blocks run 0-15; endpoint and input-endpoint blocks run 0-7; VM contexts run 0-15; surface checkers and VTG controls run 0-3.

## Unresolved Cross-Chunk References

- The start of `MMHUBBUB_WARMUP_CONTROL_STATUS` is outside this chunk, including its register comment and all shift definitions.
- The end of `HUBPRET0_HUBPRET_READ_LINE_STATUS` is outside this chunk, including remaining shift definitions and masks.
- The surrounding file contains additional DCN register families before and after this range, including likely sibling HUBP/HUBPREQ/HUBPRET/CURSOR instances not covered here.
- Register offsets, block base addresses, generated include guards, and any aliases or instance replication macros are outside this line range.
- Runtime users in AMDGPU display code are outside this chunk; this report identifies the constants available here but does not prove which paths program each field.
- Hardware value enumerations and programming sequences are not documented in these macros and require the relevant DCN register specification or consumer code.
