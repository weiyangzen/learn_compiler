# Chunk Research: chunk_e1fee4a6b2a8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 7158-9826

## Scope

This chunk is a generated AMD DCN 2.0 register field mask/shift header segment. It contains only C preprocessor constants; there are no functions, types, variables, executable statements, or standalone register addresses in this range.

The requested range starts in the middle of the `MMHUBBUB_CLOCK_CNTL` register definition: lines 7158-7166 contain only the mask macros, while the matching shift macros are immediately before this chunk. The range then covers MMHUBBUB reset/status fields, MCIF counters, three DC perfmon blocks, a large Azalia/HDA audio register field section, DCHUBBUB/VM/hubbub arbitration fields, and the beginning of HUBP0/HUBPREQ0 surface-request programming. It ends cleanly at `HUBPREQ0_NOM_PARAMETERS_7`; additional HUBPREQ0 delivery/cursor/memory-power fields continue after the chunk.

## APIs And Data Defined

The API surface is a collection of macro constants following the generated naming pattern:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask.

Major register groups visible in this chunk:

- `MMHUBBUB_*` and `DMU_IF_ERR_STATUS`: clock-gate masks, soft reset bits for VGA/VGAIF/WBIF0/DMUIF, DMU outstanding-read error/status clear bits, and VGA/WBIF0 client unit IDs.
- `MCIF_*`: memory-client latency counter enable/urgent-only control, write-combine timeout, and phase 0-2 outstanding counters.
- `DC_PERFMON4_*`, `DC_PERFMON5_*`, and `DC_PERFMON6_*`: repeated perf-counter control blocks. They define event select, counted-value select, increment mode, run/stop controls, interrupt enable/status/ack fields, 64-bit counter value pieces, high/low read selects, state selection, report count, and perfmon clock/run enable fields.
- `AZF0STREAM0` through `AZF0STREAM15`: Azalia stream indirect index/data field masks for stream register-window access.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7` and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`: Azalia codec endpoint and input-endpoint indirect index/data field masks.
- `AZALIA_*`: HDA controller and codec-root fields for clock gating, audio DTO, SOCCLK, DMA control, RIRB/DP/CORB control, cyclic-buffer position/sync, payload capabilities, stream arbitration, input/output CRC controls/results, memory power control/status, codec root IDs/revision, channel count, supported sizes/rates, stream formats, power states, reset, subsystem ID, converter synchronization, GTC offsets, and audio port connectivity.
- `DCHUBBUB_SDPIF_*` and `DCN_VM_*` near the SDPIF block: secure-display path configuration, force-IO status, framebuffer/AGP/local-HBM aperture location registers, local-HBM address locking, per-pipe surface and metadata security levels, and SDPIF memory power control/status.
- `DCHUBBUB_RET_PATH_*`: return-path DCC configuration entries for instances 0-11, memory power control/status, and hubbub CRC control/value fields.
- `DCHUBBUB_ARB_*`, `VTG0_CONTROL` through `VTG5_CONTROL`, `DCFCLK_CNTL`, `FMON_CTRL`, and other `DCHUBBUB_*`: arbitration outstanding-request limits, saturation/QoS forcing, DRAM state control, watermark sets A-D for urgency/self-refresh/DRAM clock change, watermark change request/ack, timeout enables, global timer, surface check addresses, VTG enable/selection, soft reset, clock control, performance measurement windows, vline snapshot, timeout detection/interrupts, debug index/data, and frequency monitor controls.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: per-VM-context page-table control and base/start/end address high/low fields, plus default/fault address and VM fault control/status fields.
- `HUBP0_*`: HUBP instance 0 surface pixel format, rotation, mirroring, address/tiling config, primary/secondary luma/chroma viewport starts and dimensions, request sizing for luma/chroma, HUBP enable/blank/disable/VTG/timeout/underflow controls, HUBP clock gates/status, VMPG config, debug data, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ0_*`: HUBPREQ instance 0 surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface/flip/queue/frame pacing/in-use status, expansion mode, TTU QoS watermarks, TTU request-delivery controls for surfaces and cursors, VM system aperture/default/fault/page-table context 0 fields, L1 TLB control, blank/scaler/prefetch/vblank/flip/nominal timing parameters.

## Control Flow

There is no direct control flow in this chunk. All behavior is created by consumers that include this header and use these constants in register read/modify/write helpers.

The implicit runtime flow is hardware-programming flow:

1. Driver code selects a register address from the matching DCN 2.0 address headers or register tables outside this file.
2. It packs a field value with the `__SHIFT` and `MASK` macros from this header.
3. It writes or reads the MMIO register through AMDGPU/DC register-access helpers.
4. Hardware state changes according to the programmed register: audio DMA/codec behavior, hubbub arbitration and watermarks, VM translation/fault handling, HUBP surface fetch, flip handling, prefetch timing, TTU QoS, and perfmon counters.

The perfmon groups imply a common programming sequence outside this chunk: choose event/control selectors, enable counting and interrupts as needed, read low/high counter values, and acknowledge status bits. The VM/HUBP/HUBPREQ fields imply sequencing constraints outside this header, such as configuring VM apertures and page tables before enabling fetches, and programming surface address/tiling/pitch/viewport/timing fields around flips and blanking.

## State And Data Effects

This file segment defines compile-time constants only. It does not allocate storage, mutate memory, perform MMIO, or maintain state by itself.

State affected indirectly by consumers includes:

- MMHUBBUB/VGAIF/WBIF0/DMUIF reset, clock, memory-power, and error status.
- MCIF latency/outstanding/write-combine diagnostic counters.
- DC perfmon instances 4, 5, and 6 state, selected events, counter values, interrupt status, and acknowledgements.
- Azalia audio controller, codec-root, stream, endpoint, input-endpoint, DMA, CRC, payload, and memory-power state.
- DCHUBBUB arbitration, security, return-path DCC, CRC, timeout, clock, timer, and frequency-monitor state.
- DCN VM context page-table ranges, fault defaults, fault reporting, and TLB behavior.
- HUBP0/HUBPREQ0 fetch state for surface format, tiling, viewport, VMID, addresses, metadata addresses, flips, queueing, TTU/QoS, prefetch, vblank, flip, and nominal delivery timing.

Because these are masks and shifts, the main invariant is field-layout accuracy. A wrong bit offset or mask silently programs the wrong hardware bits.

## Dependencies

- This chunk depends on the surrounding generated header conventions and the rest of `dcn_2_0_0_sh_mask.h` for adjacent field definitions. The first visible register, `MMHUBBUB_CLOCK_CNTL`, has its shifts before line 7158.
- Consumers need matching register-address definitions from the DCN 2.0 ASIC register headers; this file supplies field layouts, not register offsets.
- The constants are consumed by AMD display driver register macros and helpers, typically through generated register lists that pair address symbols with `__SHIFT`/`MASK` symbols.
- The field names depend on DCN 2.0 hardware blocks: MMHUBBUB, MCIF, DC_PERFMON, Azalia/HDA, DCHUBBUB, DCN VM, HUBP0, and HUBPREQ0.
- Many fields are meaningful only in combination with other generated headers and driver logic outside this chunk, such as clock/power sequencing, display-mode timing calculations, VM setup, surface flip paths, and audio stream setup.

## Risks And Invariants

- The chunk boundary splits `MMHUBBUB_CLOCK_CNTL`: only masks are visible here, with corresponding shifts above the requested range. Any per-register analysis must merge that register with the previous chunk.
- The file is likely generated from hardware register descriptions. Manual edits risk desynchronizing this header from address headers, register tables, firmware expectations, or other ASIC generations.
- Repeated register families are easy to corrupt mechanically. `DC_PERFMON4/5/6`, `AZF0STREAM0..15`, endpoint/input-endpoint 0..7, VM contexts 0..15, DCC CFG 0..11, VTG 0..5, and luma/chroma HUBP/HUBPREQ register pairs must preserve instance numbering and field symmetry.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and signed-looking `long` suffixes must be preserved exactly for the kernel's existing macro style and C integer behavior.
- Some fields are status/ack/clear bits, such as perfmon interrupt ack, VM fault status, timeout clear, underflow clear, watermark-change ack, and DMU error clear. Consumers must know write-one-to-clear or latch behavior from hardware docs; the macro names alone do not encode full side effects.
- Address fields are split across LSB/MSB registers and often include system/snoop/TMZ attribute bits in the MSB register. Consumers must avoid treating all MSB bits as address bits.
- HUBPREQ0 timing and TTU/QoS fields encode calculated display pipeline timing. Incorrect values can cause underflow, missed flips, VM faults during fetch, or unstable power-management transitions.
- Security/TMZ/VM fields overlap display fetch, metadata, and fault-default behavior. Incorrect programming can affect protected-content paths or fault isolation.

## Unresolved Cross-Chunk References

- The start of `MMHUBBUB_CLOCK_CNTL` is before this chunk; its shift macros are not in the requested range.
- Additional HUBPREQ0 registers continue after line 9826, including per-line delivery, cursor settings, ref-frequency conversion, DRQ limits, and HUBPREQ memory-power fields.
- Register address macros and block instance address mappings are outside this `_sh_mask.h` file segment.
- The driver code that uses these constants for register programming, sequencing, and read/modify/write access is outside this chunk.
- Hardware reset values, access types, write-one-to-clear semantics, and legal enumerated values are not present in this header.
- The source generator or canonical register database for these masks is not visible in this range.
