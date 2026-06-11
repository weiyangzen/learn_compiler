# Research: sources/bpf-next/arch/arm/vfp/vfpmodule.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfpmodule.c`
- Main VFP subsystem manager: detects hardware, registers undef hooks, lazily saves/restores per-thread VFP state, handles bounce/emulation paths, CPU PM/hotplug, signal save/restore, and optional kernel-mode NEON access.
- Important symbols include `vfp_current_hw_state`, `vfp_notifier`, `vfp_support_entry`, `VFP_bounce`, `vfp_sync_hwstate`, `kernel_neon_begin/end`, and `vfp_init`. Dependencies are broad (`undef_hook`, per-thread state, cpuhp, perf, PM, NEON/VFP register macros); key risks are concurrency/state ownership across CPU migration, correctly distinguishing synchronous vs. asynchronous exceptions, and not corrupting user VFP state during kernel NEON use.
