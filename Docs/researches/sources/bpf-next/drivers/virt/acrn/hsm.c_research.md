# Research: sources/bpf-next/drivers/virt/acrn/hsm.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/hsm.c`
- Purpose: main miscdevice frontend for ACRN HSM, mapping ioctls and sysfs operations to hypercalls and internal VM helpers.
- Important symbols/config: file ops `acrn_dev_open`, `acrn_dev_ioctl`, `acrn_dev_release`; sysfs `remove_cpu`; miscdevice `acrn_dev` named `acrn_hsm`; module init checks `x86_hyper_type == X86_HYPER_ACRN` and `ACRN_FEATURE_PRIVILEGED_VM`.
- Dependencies: internal helpers from other ACRN files, direct hypercall wrappers from `hypercall.h`, `copy_{from,to}_user`, `memdup_user`, page pinning, CPU hotplug, and CPUID feature detection.
- Integration role: each open file owns one `struct acrn_vm`; ioctls create/destroy/start/pause/reset VMs, map memory, assign devices, configure ioreq/eventfd/irqfd, inject interrupts, and query power-management state.
- Risks: ioctl surface is large and stateful; many commands trust hypervisor-side validation after only basic reserved-field checks; resource cleanup depends on `acrn_vm_destroy()` and per-feature deinit paths; `remove_cpu_store()` temporarily offlines CPUs before hypercall success is known.
- Study notes: invalid VM state is rejected for all ioctls except `CREATE_VM`; PM ioctl handling is split into `pmcmd_ioctl()` with different buffer types per subcommand.
