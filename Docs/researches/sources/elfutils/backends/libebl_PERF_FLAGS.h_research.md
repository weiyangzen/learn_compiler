# Research: sources/elfutils/backends/libebl_PERF_FLAGS.h

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/libebl_PERF_FLAGS.h`
Purpose: internal mapping from Linux `perf` sampled-register bitmasks to the minimal register sets needed for unwinding. Important config: architecture-gated inclusion of `asm/perf_regs.h`, per-arch mask macros like `PERF_FRAME_REGISTERS_I386`, `..._X86_64`, `..._ARM`, `..._AARCH64`, and helper `generic_sample_sp_pc`. Integration role: lets backends or higher layers request enough sampled registers for stack unwinding; risk is compile-time platform dependence and silent fallback to `0` masks when kernel headers for the target arch are unavailable.
