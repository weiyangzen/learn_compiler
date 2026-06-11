# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_mchbar_regs.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_mchbar_regs.h`
- Purpose: register definitions for the MCHBAR mirror and related memory-controller/chipset registers visible to i915.
- Important symbols: mirror bases (`MCHBAR_MIRROR_BASE*`), stolen-memory registers, DRAM config registers (`MAD_DIMM_*`, `SKL_MAD_*`, `BXT_D_CR_DRP0_DUNIT`), package power/temperature registers, GT perf status, and many field masks.
- Dependencies/configuration: pure register-definition header built on `i915_reg_defs.h`.
- Integration role: shared constants for low-level platform probing, memory sizing, power/frequency reading, and GVT MMIO iteration.
- Risks: these definitions encode generation-specific layouts; misuse across platforms can read nonsense. Comments note Haswell mirror write limitations.
- Study notes: group the content by theme: stolen-memory discovery, DRAM topology, package power/thermal telemetry, and GT perf state.
