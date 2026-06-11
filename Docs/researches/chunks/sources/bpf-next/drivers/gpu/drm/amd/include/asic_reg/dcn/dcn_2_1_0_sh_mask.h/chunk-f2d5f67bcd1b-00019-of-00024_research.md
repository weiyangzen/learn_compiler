## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a register bitfield header for DCN 2.1.0 display-stream compression hardware. It contains `__SHIFT` and `__MASK` macros for DSC-related MMIO registers, covering the tail of `DSCC0` plus repeated blocks for DSC instances `1` through `4`, their input interfaces (`DSCCIFx`), top-level clock/debug control (`DSC_TOPx`), and performance monitor blocks (`DC_PERFMON19` through `DC_PERFMON22`).

Important symbols are grouped by hardware sub-block:
- `DSCCx_DSCC_CONFIG0/1`, `STATUS`, `INTERRUPT_CONTROL_STATUS`: core compressor configuration, double-buffer update state, and rate-buffer overflow/underflow interrupt bits.
- `DSCCx_DSCC_PPS_CONFIG0` through `PPS_CONFIG22`: DSC Picture Parameter Set packing, including version, bits-per-component/pixel, chunk/slice/picture dimensions, transmit/decode delays, scale intervals, BPG offsets, RC model size, RC thresholds, and QP/BPG range tables.
- `DSCCx_DSCC_MEM_POWER_CONTROL`, `*_SQUARED_ERROR_*`, `MAX_ABS_ERROR*`, `RATE_BUFFER*_MAX_FULLNESS_LEVEL`, `TEST_DEBUG_BUS_ROTATE`: memory power state, quality/error telemetry, buffer fullness instrumentation, and debug-bus selection.
- `DSCCIFx_DSCCIF_CONFIG0/1`: input pixel format, bits per component, picture dimensions, and underflow handling for the DSC input interface.
- `DSC_TOPx_DSC_TOP_CONTROL` / `DSC_TOPx_DSC_DEBUG_CONTROL`: clock enable/gating and debug mux control.
- `DC_PERFMONyy_*`: programmable event counters and monitor control/state, including event select, count mode, run/stop selection, interrupt status/ack, and high/low counter value fields.

Dependencies and integration role: this header is usable only as a symbolic bitfield map. Driver code elsewhere must supply the register addresses and MMIO read/write helpers, then combine these macros to pack/unpack register values for DSC bring-up, PPS programming, runtime status checks, and perf diagnostics. The repetition across `DSCC1`..`DSCC4` shows a per-instance hardware template rather than different semantics per block.

Risks in this chunk are mostly maintenance and correctness risks. The file is highly repetitive, so instance mixups (`DSCC2_` vs `DSCC3_`) are easy. Many PPS fields are densely packed and nonuniform, so bad masking/shifting can silently corrupt adjacent fields. Interrupt/status macros do not encode behavior such as write-1-to-clear, so callers must know register semantics from another source. This is also only a partial view: the chunk starts mid-definition and ends truncated at `DSCC4_DSCC_MAX_ABS_ERROR1`, so any audit must account for missing surrounding declarations.

Study notes: learn one `DSCCx` block first, then treat later instances as mechanically duplicated. `PPS_CONFIG0-22` is the main path to understanding DSC setup, `DSCCIFx` is the upstream feeder, `DSC_TOPx` is gating/debug, and `DC_PERFMONyy` is observability. The `addressBlock:` comments are useful anchors for mapping macros back to hardware register regions.
