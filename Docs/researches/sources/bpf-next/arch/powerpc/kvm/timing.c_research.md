# Research: sources/bpf-next/arch/powerpc/kvm/timing.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/timing.c`
Implements per-vCPU exit-timing statistics, debugfs exposure, and reset support under `CONFIG_KVM_EXIT_TIMING`. Important entry points are `kvmppc_init_timing_stats()`, `kvmppc_update_timing_stats()`, `add_exit_timing()`, and `kvmppc_create_vcpu_debugfs_e500()`, with data stored in `vcpu->arch.*timing*` arrays and rendered through `seq_file`. Integration is with KVM exit accounting and debugfs; risks are unlocked reads in `kvmppc_exit_timing_show()` and the `sum_squared` display being scaled linearly by `tb_ticks_per_usec`, which is not dimensionally a true squared-time conversion.
