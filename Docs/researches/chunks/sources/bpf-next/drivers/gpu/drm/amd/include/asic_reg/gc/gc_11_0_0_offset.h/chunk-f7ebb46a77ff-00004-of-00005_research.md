## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a register-offset definition header for AMD GPU GC 11.0.0 blocks. It contains only C preprocessor constants: `reg...` names mapped to hexadecimal register offsets, plus matching `..._BASE_IDX` constants, almost all set to `1`. The file is a hardware-facing ABI surface: driver code can use these symbols to program, inspect, or dump specific GPU registers without embedding raw offsets.

Important visible register groups include:

- CP MES/MEC/RS64 control and state registers around `0x2811`-`0x2aac`, including scratch, instruction pointer, machine-status-like registers, interrupt data, doorbell controls, local aperture/base/mask registers, data-cache aperture windows, and GFX RS64 interrupt/state registers.
- Cache/channel decode blocks:
  - `gc_gl1dec`, base `0x33400`, with GL1 arb/status and UTCL0 controls.
  - `gc_chdec`, base `0x33600`, with channel arbitration, credits, status, and clock-gating controls.
  - `gc_gl2dec`, base `0x33800`, with GL2 control, address-match, writeback/invalidate, stall, and priority registers.
  - `gc_gl1hdec`, base `0x33900`, with GL1H arbitration/credit/burst controls.
- Performance counter data block `gc_perfddec`, base `0x34000`, defining many `*_PERFCOUNTER*_LO/HI` registers for CP, GRBM, GE, PA, SPI, PC, SQ/SQG, SX, GDS, TA/TD/TCP, GL1/GL2, CH, CB/DB, RLC/RMI/GCR, UTCL1, GUS, etc.
- Performance counter selection/control block `gc_perfsdec`, base `0x36000`, defining `*_PERFCOUNTER*_SELECT`, `SELECT1`, mode/control/filter registers, SQ thread trace registers, and RLC SPM/perfmon registers.
- RTAVFS/GRTAVFS blocks around `0x4b00` and `0x4b40`, defining register address/data/control/status plus target frequency/voltage, reset, PSM, and clock controls.
- CP hypervisor/microcode-visible block `gc_cphypdec`, base `0x3e000`, including aliases for PFP/ME/MEC microcode address/data registers and instruction/data-cache base/bound registers.
- RLC block `gc_rlcdec`, base `0x3b000`, beginning at `regRLC_CNTL` and continuing through timers, interrupts, microcode control, clock counters, doorbells, clock/power-gating controls, and status registers. The chunk ends mid-definition at `regRLC_SERDES_R...`, so the visible RLC section is incomplete.

Dependencies are implicit rather than expressed in this chunk. There are no visible includes, structs, functions, or enums. Consumers are expected to be other AMDGPU DRM source files or generated register helpers that include this header and combine these offsets with base-index logic and register read/write macros. The repeated `*_BASE_IDX` constants are part of that integration contract.

Several symbols intentionally alias the same offset. Examples visible here include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, plus MES/MEC aliases such as `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO`. These aliases likely reflect different naming contexts for the same hardware register; edits must preserve them if downstream code uses either spelling.

Main risks are hardware accuracy and generated-header drift. A single wrong offset or missing alias can break GPU initialization, firmware loading, performance counter programming, tracing, power management, virtualization, or debug paths. The chunk provides offsets only, not bit masks or field meanings, so correct use depends on companion mask/shift headers or hardware documentation not visible here. Because the source is partial and ends abruptly, no conclusions should be drawn about header guards, generation metadata, later RLC registers, or final file structure.

Study notes: read this file as a register map, not normal handwritten logic. Track each address-block comment, offset range, and alias set. For code navigation, search for specific macro names such as `regCP_MES_IC_BASE_LO`, `regSQ_THREAD_TRACE_CTRL`, `regRLC_SPM_PERFMON_CNTL`, or `regCP_PFP_UCODE_ADDR` to find the driver paths that program firmware, collect perf counters, or configure tracing/power features.
