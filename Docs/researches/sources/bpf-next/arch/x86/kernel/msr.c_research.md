# Research: sources/bpf-next/arch/x86/kernel/msr.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/msr.c`
- Purpose: `/dev/cpu/*/msr` character driver for privileged user-space RDMSR/WRMSR access.
- Key symbols/config: file ops `msr_read`, `msr_write`, `msr_ioctl`, `msr_open`; hotplug-managed device creation via `cpuhp_setup_state`; module param `allow_writes` with `on`/`off`/`default`.
- Dependencies/integration: requires `CAP_SYS_RAWIO`, checks CPU online/MSR feature, consults lockdown via `security_locked_down(LOCKDOWN_MSR)`, uses `rdmsr_safe_on_cpu()`/`wrmsr_safe_on_cpu()` and register-array ioctls.
- Risks/study notes: writes taint kernel with `TAINT_CPU_OUT_OF_SPEC`; default write policy only rate-limits a warning and still allows the write; read/write ABI requires 8-byte chunks and uses file offset as MSR number.
