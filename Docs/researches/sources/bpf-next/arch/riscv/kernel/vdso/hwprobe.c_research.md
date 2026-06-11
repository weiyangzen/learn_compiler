# Research: sources/bpf-next/arch/riscv/kernel/vdso/hwprobe.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/hwprobe.c`
VDSO-side `riscv_hwprobe` acceleration. It can answer “all CPUs” queries and homogeneous-CPU `WHICH_CPUS` queries from cached VVAR data, otherwise it falls back to the syscall symbol `riscv_hwprobe`.

Key helpers are `riscv_vdso_get_values()` and `riscv_vdso_get_cpus()`. They rely on `vdso_u_arch_data.ready`, `homogeneous_cpus`, and `all_cpu_hwprobe_values[]`. Unknown keys are normalized to `key = -1, value = 0`, matching syscall behavior.

Integration role is a fast userspace ABI path tied directly to `sys_hwprobe.c`’s boot-time cache fill. Risk is consistency: VDSO and syscall semantics must stay aligned for valid/invalid keys and mask behavior.
