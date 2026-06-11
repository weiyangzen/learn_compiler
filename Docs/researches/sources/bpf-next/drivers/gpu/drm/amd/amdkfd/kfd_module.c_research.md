# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_module.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_module.c`
- Purpose: top-level KFD module init/exit sequencing, exposed through `kgd2kfd_init/exit`.
- Important symbols: `kfd_init`, `kfd_exit`, parameter validation on `sched_policy` and `max_num_of_queues_per_device`.
- Dependencies: chardev, topology, process workqueue, procfs, and debugfs initialization helpers.
- Integration role: bootstraps KFD subsystems in a fixed order and tears them down in reverse-ish order.
- Risks: procfs init failure is ignored intentionally, so operational visibility may silently degrade; this file assumes external module params are already defined and sane.
- Study notes: there is no `module_init`/`module_exit` here; this is the bridge entry from amdgpu/KGD into KFD.
