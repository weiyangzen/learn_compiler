# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gt_regs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gt_regs.h`
Massive GT-wide register-definition header covering forcewake, GT/media offsets, MCR selectors, MOCS/L3 controls, power/RC states, fuse readout, performance-limit reasons, clock-gating/chicken bits, and many architecture-specific tuning registers. It depends on `xe_reg_defs.h` and serves as foundational hardware vocabulary for GT bring-up, power management, memory/cache setup, fuse discovery, and workarounds. Risks/study notes: many definitions are highly platform-specific or MCR/multicast-sensitive, several fields reuse “reserved” bits with architecture-dependent meaning, and callers must know whether a given macro is plain `XE_REG` or `XE_REG_MCR`.
