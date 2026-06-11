# Research: sources/bpf-next/arch/x86/xen/suspend.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/suspend.c`
Purpose: Xen arch-neutral suspend/resume orchestration for x86, including time memory, PMU teardown/reinit, and per-CPU speculative-control save/restore.
Key pieces: `xen_arch_pre_suspend()`, `xen_arch_post_suspend()`, `xen_arch_suspend()`, `xen_arch_resume()`, and per-CPU callbacks `xen_vcpu_notify_suspend()`/`restore()`.
Integration/risk/study: depends on PV/HVM-specific suspend helpers, local tick control, MSR `SPEC_CTRL`, and PMU lifecycle; study the ordering: PMU finishes before suspend, time area restored before resumed time reads.
