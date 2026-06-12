# Chunk Research: chunk_e4c5620b748a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 17737-20265

## Scope

This chunk is a generated AMD DCN 4.2.0 register shift/mask header slice. It contains preprocessor definitions for hardware register bit fields, not executable code. Each visible API item follows the generated contract:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range defines 2,094 `#define` constants across DCHUBBUB return-path, DCHUBBUB core arbitration/status/VM, HUBP0, HUBPREQ0, HUBPRET0, CURSOR0, DC_PERFMON6, and the beginning of HUBP1. The chunk starts at `DCHUBBUB_SDPIF_MEM_PWR_STATUS`, whose companion control register is in the previous chunk, and ends inside `HUBP1_DCHUBP_MALL_SUB_VP`, before that register's remaining field and masks.

## Address Blocks And Register Groups

Visible address blocks:

- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return-path memory power, CRC, DCC statistics, compression buffer, DET sizing, memory power modes/status, debug index/data.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, watermarks A-D, host VM control, watermark change control, MALL control, timeout control/status, global timer, surface check addresses, VTG controls, soft reset, clock controls, latency/performance measurement, FMON, debug index/data.
- `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` counter/control/value masks.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: DCN VM context 0-15 page table controls, base/start/end addresses, default address, VM fault control/status/address.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: HUBP0 surface format/tiling/viewport/request-size/control/clock/MALL/debug/measurement/status masks.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: HUBPREQ0 surface pitch/address/meta-address/control/flip/TTU/VM/aperture/prefetch/timing/nominal/delivery/cursor/memory-power/status masks.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: HUBPRET0 control, memory power, read-line controls, interrupt fields, read-line value/status masks.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: CURSOR0 control, surface address, size/position/hot spot/stereo, cursor memory power, DMDATA, and HUBP 3DLUT masks.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON6_*` counter/control/value masks.
- `dce_dc_dcbubp1_dispdec_hubp_dispdec`: beginning of HUBP1 surface, viewport, request-size, control, clock, VMPG, MALL config, and partial MALL sub-viewport fields.

## APIs And Data Contract

The exported API is the macro namespace consumed by AMD display register helper code. The `*_SHIFT` constants encode bit positions, and the `*_MASK` constants encode the corresponding bit masks, generally as `L`-suffixed integer literals. Downstream code can combine them with register addresses from companion offset headers and helper macros that set, clear, or extract bit fields.

Important visible register contracts include:

- DCHUBBUB memory/CRC/DCC/DET/COMPBUF contracts: memory power force/disable/status fields, CRC enable/source/pipe/surface/data-source selectors, CRC value fields, DCC stat control and counters, compression-buffer and DET sizing fields, and memory-power latency/status fields.
- DCHUBBUB arbitration contracts: outstanding request limits, saturation/QOS force fields, DRAM/C-state/P-state/deep-sleep control, HVM and USR retraining controls, repeated watermark sets A-D for urgency, self-refresh enter/exit including Z8 variants, UCLK/FCLK P-state changes, and fractional urgency bandwidth.
- DCHUBBUB status/debug contracts: surface checker address/in-use fields, VTG controls, soft reset, clock gating, DCFCLK delays, performance measurement, timeout detection/interrupt status, FMON filtering, and test-debug index/data.
- VM request interface contracts: 16 repeated VM context register groups with page-table depth/block-size and 64-bit page directory/start/end logical page-number fields, plus default address and fault reporting controls.
- HUBP0/HUBP1 contracts: surface format, address config, tiling config, primary/secondary viewport starts and dimensions for luma/chroma, request-size config, HUBP blank/reset/underflow/timeout/TTU controls, clock gating/status, VMPG, MALL, debug, measurement, and MALL status fields.
- HUBPREQ0 contracts: surface pitch/addressing, flip programming and interrupt fields, current/in-use addresses, expansion, TTU/QOS, DMDATA VM control, system aperture, L1 TLB, blank/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor timing, memory power, UCLK P-state forcing, and status registers.
- HUBPRET0 contracts: HUBP return control, memory power, read-line tracking, and interrupt enable/status/clear/mask fields.
- CURSOR0 contracts: cursor enable/mode/format, TMZ and pitch fields, surface address and geometry, stereo/destination offset, memory power, DMDATA address/control/QOS/status/software access, and 3DLUT control/address/DLG fields.
- DC_PERFMON5 and DC_PERFMON6 contracts: performance counter selection, state, run-window/trigger controls, current value, high/low capture registers, and interrupt/control bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants, and control flow is entirely in downstream C code that includes this header and uses these constants in register access paths.

The practical flow is:

1. A DCN 4.2 component includes `dcn/dcn_4_2_0_sh_mask.h`.
2. Register table code selects a hardware register address from a companion offset/header definition.
3. Helper macros or inline functions use the visible shift/mask constants to compose writes or decode reads.
4. Hardware state changes occur through MMIO register access outside this file.

## State And Semantics

The chunk defines immutable compile-time constants. It does not allocate storage and has no C variables, functions, structs, or local state.

The semantic state modeled by the constants is hardware state:

- Power state: DCHUBBUB SDPIF/return-path/COMPBUF/DET/METAFIFO/DCC-skid/HUBPREQ/HUBPRET/CURSOR memory power fields, sleep/wake/enter latency fields, clock gating, and soft-reset controls.
- Display fetch and timing state: HUBP viewport, tiling, request size, prefetch, vblank, flip, nominal timing, per-line delivery, cursor, VTG, and read-line fields.
- Memory-management state: VM contexts 0-15, page table base/start/end bounds, VM default address, VM fault control/status/address, aperture, DMDATA VM, and L1 TLB controls.
- Arbitration/QOS state: watermarks A-D, urgency bandwidth, self-refresh, Z8, P-state/F-state controls, host VM force controls, MALL selection/status, and timeout status.
- Debug/performance state: CRC/DCC stats, DCHUBBUB measurement, FMON, perfmon blocks, status registers, debug muxes, and test debug index/data.

Repeated groups are a major part of the semantics. For example, VM context 0-15 fields are structurally identical with only the context number changed, and DCHUBBUB watermark groups A-D repeat the same kinds of urgency/self-refresh/P-state fields for different watermark sets. HUBP1 begins mirroring the earlier HUBP0 register layout, but the visible chunk stops before the HUBP1 group is complete.

## Dependencies

This header depends only on the C preprocessor and its include guard. Its constants are meaningful when paired with:

- DCN 4.2 register address definitions from companion generated headers, especially the matching DCN 4.2 offset/address headers.
- AMD display register helper macros that apply `*_SHIFT` and `*_MASK` constants to MMIO values.
- DCN 4.2 display code that includes this file, including visible includes in `display/dmub/src/dmub_dcn42.c`, `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `display/dc/gpio/dcn42/*`, `display/dc/irq/dcn42/irq_service_dcn42.c`, and `display/dc/resource/dcn42/dcn42_resource.c`.
- Firmware/shared command structures for some cursor field names, such as `CURSOR0_0_CURSOR_CONTROL__*` fields mirrored in `display/dmub/inc/dmub_cmd.h`.

The source is generated hardware-description data. Correctness depends on the ASIC register specification matching the generated shifts and masks.

## Risks And Edge Cases

- The chunk starts with `DCHUBBUB_SDPIF_MEM_PWR_STATUS`; `DCHUBBUB_SDPIF_MEM_PWR_CTRL` and `SDPIF_REQUEST_RATE_LIMIT` are immediately before the requested range. A per-file merge must connect these as one logical SDPIF group.
- The chunk ends after `HUBP1_DCHUBP_MALL_SUB_VP__SUB_VP_START_LINE_S0__SHIFT`; the `S1` shift and all masks for this register are in the next chunk. Using only this chunk would leave the register contract incomplete.
- Many macros have nearly identical repeated names. Off-by-one copy/generation errors in context numbers, HUBP instance numbers, or watermark set letters would compile cleanly but target the wrong field.
- Several masks occupy high bits or full 32-bit widths, such as `0xFFFFFFFFL`, `0x80000000L`, and high-bit status/clear fields. Signedness assumptions in consumers can cause subtle issues if values are not handled as unsigned register values.
- Some control/status registers combine writable control bits, write-one-clear bits, interrupt enables, and read-only status bits in the same register. Incorrect helper usage can accidentally clear or preserve hardware state incorrectly.
- Power, reset, MALL, VM fault, and P-state/QOS fields affect global display behavior. A wrong mask can create display hangs, underflow, stale faults, memory-power sequencing problems, or incorrect low-power entry/exit.
- The generated name `DCHUBBUB_ARB_DISABL_EXIT_DEEPSLEEP_WHEN_PREFETCH_START_PENDING` appears misspelled as `DISABL`; downstream code must use the generated spelling exactly.
- HUBP0 and HUBP1 share field shapes, but this chunk only contains a complete HUBP0 block and an incomplete HUBP1 prefix. Consumers must not infer that all HUBP1 masks are visible here.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the DCHUBBUB SDPIF group, including `SDPIF_REQUEST_RATE_LIMIT` and `DCHUBBUB_SDPIF_MEM_PWR_CTRL`.
- The next chunk completes `HUBP1_DCHUBP_MALL_SUB_VP` and continues the rest of HUBP1, likely including HUBPREQ1, HUBPRET1, cursor/perfmon, and later repeated pipe instances.
- Register address definitions are outside this file or in earlier/later generated headers; this chunk only supplies shift/mask values.
- The helper macros that consume these constants, such as register field setters/getters, are outside the requested range.
- Hardware behavior for field values is not described in this header. The chunk exposes bit positions and masks, but value enumerations and sequencing rules must come from the ASIC specification or the DCN driver code that programs these registers.
