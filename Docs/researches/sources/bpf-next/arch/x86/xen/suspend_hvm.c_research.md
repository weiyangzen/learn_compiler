# Research: sources/bpf-next/arch/x86/xen/suspend_hvm.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/suspend_hvm.c`
Purpose: HVM-specific post-suspend fixup after successful or cancelled suspend.
Key pieces: reinitializes shared info and vcpu state when not cancelled; restores vector callbacks either per-CPU (`xen_set_upcall_vector`) or globally (`xen_setup_callback_vector`); re-unplugs emulated devices.
Integration/risk/study: tiny but critical; depends on upcall delivery mode and device unplug state surviving migration/resume.
