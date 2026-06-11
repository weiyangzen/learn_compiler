## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

Partial-view register-offset header for AMD DCN 1.0 display hardware. This chunk is entirely preprocessor data: `#define` constants mapping symbolic register names to MMIO offsets, plus matching `*_BASE_IDX` selectors. The visible range covers display composition, output formatting, timing generation, display I/O, and monitoring blocks.

- Purpose: provide stable register-address symbols for low-level DRM/AMDGPU display code. The `addressBlock` comments and `base address` annotations segment the register map by IP block and instance.
- Important symbols/configuration:
  - `mmMPCC[0-3]_...`: Multi-Plane Compositor/Combiner control, source selection, offsets, background color, stall/status.
  - `mmMPC_*`, `mmADR_*`, `mmCUR*_*`: MPC global config, CRC/perfmon, and vupdate lock coordination.
  - `mmABM[0-1]_...`: adaptive backlight management, PWM, ACE, histogram/luma statistics, brightness locks.
  - `mmFMT[0-5]_...`, `mmOPPBUF[0-5]_...`, `mmOPP_PIPE[0-5]_...`, `mmOPP_PIPE_CRC[0-5]_...`: output pixel processor formatting, dither/clamp, stereo/420 mapping, pipe buffer/CRC.
  - `mmODM[0-5]_...`, `mmOTG[0-5]_...`, `mmOPTC_*`: output data merger and timing-generator programming. OTG blocks expose full timing/control state: totals, blank/sync windows, interrupts, CRC windows, test pattern, stereo, DRR, global sync, update locks.
  - `mmDAC_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmHPD[0-5]_*`, `mmDP_AUX[0-1]_*`: physical-output and sideband I/O control for DAC, DDC/I2C, hotplug detect, and DisplayPort AUX.
  - `mmDC_PERFMON15..19_*`: perf-counter/perfmon register groups attached to several display subsystems.
  - Nearly every visible symbol has `*_BASE_IDX 2`; driver code likely pairs the offset with this index when selecting the register aperture/bank.
- Dependencies: no code-level dependencies in the chunk beyond the C preprocessor, but these names are clearly designed to be consumed with companion bitfield/mask headers and MMIO read/write helpers elsewhere in the AMD display stack. The repeated naming/instance patterns imply generated output from an ASIC register database.
- Integration role: this is ABI-critical hardware-description data. Higher-level display pipeline code uses these numeric constants to program planes, compositors, output pipes, timing generators, backlight control, connector probing, and debug/perf capture. The replicated instance groups (`0..5`) mirror the hardware’s multiple pipes/links.
- Risks:
  - Numeric correctness is everything; a single wrong offset or wrong instance suffix would silently target the wrong register.
  - Heavy repetition across `FMT/OTG/HPD/AUX` instances makes copy/paste or generation drift hard to spot in review.
  - The file is partial here; `DP_AUX1` is truncated, so conclusions should stop at visible symbols only.
  - `BASE_IDX` uniformity may hide important bank-selection assumptions if reused across different ASIC generations.
- Study notes:
  - Read the file by `addressBlock` comments, not linearly; each block maps to a hardware functional unit.
  - The repeated per-instance layouts are useful for learning hardware topology and stride patterns.
  - OTG sections are the richest part of this chunk and likely central for understanding scanout timing, interrupts, CRC capture, and dynamic refresh behavior.
  - Perfmon groups suggest that display-block instrumentation is first-class and likely referenced by debug or profiling paths.
