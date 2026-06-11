# Research: sources/bpf-next/arch/x86/hyperv/hv_crash.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_crash.c`
- Purpose: root-partition crash/kdump support for devirtualizing Hyper-V during Linux or hypervisor crashes so hypervisor RAM is captured in vmcore.
- Important symbols/config: `hv_crash_enabled`, `hv_crash_ctxt`, `hv_cda`, `crash_nmi_callback()`, `hv_crash_stop_other_cpus()`, trampoline/page-table builders, `hv_root_crash_init()`, and the naked `hv_crash_c_entry()` restore path.
- Dependencies/integration: tightly coupled to Hyper-V hypercalls (`HVCALL_DISABLE_HYP_EX`, crashdump partition events), NMI handling, kexec/crash infrastructure, APIC, page-table manipulation, and companion assembly in `hv_trampoline.S`.
- Risks/study notes: extremely fragile control-flow and state assumptions. Much code runs in NMI/crash contexts or 32-bit protected-mode callbacks from Hyper-V. The data layout between C and assembly is locked by `BUILD_BUG_ON`/fixed offsets. 5-level page tables are explicitly unsupported.
