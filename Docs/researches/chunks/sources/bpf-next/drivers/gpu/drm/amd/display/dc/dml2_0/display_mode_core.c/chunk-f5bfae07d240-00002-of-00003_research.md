## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`

This chunk is the core DML decision engine for AMD display mode validation and programming. It computes per-plane clocking, swath/DET/VM metadata needs, urgent/prefetch/immediate-flip bandwidth, MALL usage, DSC delay, vstartup limits, watermarks, and final support booleans. The visible code contains both the support-time pipeline (`dml_core_mode_support`, `dml_prefetch_check`) and the programming-time pipeline (`dml_core_mode_programming`), with many helper calculators feeding `mode_lib->ms`, `mode_lib->mp`, and scratch structs.

Important symbols and configuration:
- `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`: derive per-surface and global DPPCLK from scaling ratios, taps, pixel clock, DPP split count, and DFS/downspread rules.
- `dml_get_return_bw_mbps*`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateImmediateFlipBandwithSupport`: model return-path bandwidth under urgent, prefetch, VM, and flip traffic.
- `DSCDelayRequirement`: computes backend DSC delay from ODM mode, slice count, output format/encoder, and backend/frontend clocks.
- `CalculateMaxVStartup`, `MicroSecToVertLines`: convert timing/writeback latency into vstartup bounds, including interlace/PTIO handling and a capped nominal vblank policy.
- `dml_prefetch_check`: iterates over two state variants (`j < 2`), sweeps prefetch mode and `MaxVStartup`, then validates prefetch, dynamic metadata, VRatio, immediate flip, and DRAM/FCLK watermark support.
- `dml_core_mode_support`: large top-level validator that builds all support flags, chooses DPP/MPC/ODM/DSC topology, computes per-state clocks/bandwidth, runs prefetch/watermark checks, and selects `MaximumMPCCombine`.
- `dml_core_mode_programming`: recomputes the chosen hardware/programming values and emits concrete watermarks, TTU timing, stutter efficiency, DCC config, vstartup placement, and flip scheduling.
- Policy/config inputs are heavily driven by `mode_lib->ms.policy`, `mode_lib->ms.ip`, `mode_lib->ms.soc`, `mode_lib->ms.state`, and `mode_lib->ms.cache_display_cfg`.

Dependencies and integration role:
- This code is mostly orchestration around external calculators such as `CalculateSwathAndDETConfiguration`, `CalculateVMRowAndSwath`, `CalculatePrefetchSchedule`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateOutputLink`, `CalculateODMMode`, `CalculateUrgentLatency`, `CalculateExtraLatency`, `CalculateFlipSchedule`, and `CalculateStutterEfficiency`.
- It depends on a dense shared-state model: cached input config, per-state arrays, support/result arrays, and scratch parameter structs. Many outputs are copied between “support” and “programming” phases rather than recomputed from first principles elsewhere.
- The chunk is ABI/tooling-relevant because it determines final hardware programming knobs: clocks, DPP counts, ODM mode, DSC/FEC enablement, watermarks, prefetch windows, immediate-flip support, and MALL usage.

Risks and sharp edges:
- Very stateful and mutation-heavy: many arrays are reused across phases and across the two `j` states, so ordering bugs are easy.
- Support and programming paths duplicate substantial logic; drift is already hinted by `VBA_DELTA` comments and the inline workaround comment `VBA_ERROR ... should use NoOfDpp here`.
- Heavy reliance on magic thresholds/macros: `255` DPPCLK quantization, VM/meta line limits `32/16`, `max_allowed_vblank_nom = 1023`, iteration cap `2500`, and max prefetch-ratio macros.
- Many calculations divide by clocks, totals, or bandwidth; bad upstream inputs would cascade badly.
- The nested feasibility logic around HostVM, MALL, immediate flip, DRAM/FCLK changes, and MPC combine is hard to reason about and likely regression-prone.

Study notes:
- Track the dataflow through `mode_lib->ms.cache_display_cfg` → helper calculators → `mode_lib->ms.support`/`mode_lib->mp`.
- Treat `j` as the two candidate combine/topology states and follow how `MaximumMPCCombine` selects the final one.
- Compare `dml_prefetch_check` with the similar loop inside `dml_core_mode_programming`; they solve nearly the same scheduling problem at different stages.
- Debug builds are first-class here: `__DML_VBA_DEBUG__` logging is extensive and likely essential for understanding failures.
