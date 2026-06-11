# Research: sources/bpf-next/include/drm/intel/intel_gmd_misc_regs.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/intel_gmd_misc_regs.h`
Small misc register header containing `DISP_ARB_CTL` and `INSTPM` plus a few related bit definitions for FBC, swizzling, ordering, TLB invalidation, and power gating. It depends on `_MMIO` and `REG_BIT`, and integrates into low-level display/GT programming paths; the risk is hardware-sensitive side effects, especially around ordering and invalidate bits that are easy to set in the wrong context.
