# Research: sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.c`
- Purpose: main Nitro Enclaves userspace control plane. It manages the CPU pool, creates per-enclave anon-inode fds, assigns vCPUs and memory regions, starts enclaves, and handles enclave cleanup/events.
- Important symbols: miscdevice `nitro_enclaves`, kernel param `ne_cpus`, CPU-pool helpers (`ne_setup_cpu_pool()`, `ne_teardown_cpu_pool()`, `ne_get_cpu_from_cpu_pool()`), enclave ioctls (`NE_ADD_VCPU`, `NE_GET_IMAGE_LOAD_INFO`, `NE_SET_USER_MEMORY_REGION`, `NE_START_ENCLAVE`), lifecycle helpers (`ne_create_vm_ioctl()`, `ne_enclave_release()`), memory-region merge helper `ne_merge_phys_contig_memory_regions()`.
- Dependencies/integration: depends heavily on `ne_pci_dev` command transport, CPU hotplug, hugetlb pages, NUMA topology, vsock CID rules, and per-enclave state defined in `ne_misc_dev.h`.
- Risks: CPU pool management is invasive and failure-prone because it offlines CPUs and later reconstructs availability; user memory mapping trusts hugetlb pages and merges contiguous physical ranges before sending `SLOT_ADD_MEM`; some error paths intentionally leak already-added hypervisor state rather than trying partial rollback; lock ordering between enclave and global enclave list is explicitly important.
- Study notes: the file combines three domains: CPU pool topology policy, enclave resource ABI, and cleanup/state propagation. The core invariant is “enclaves consume whole cores from a single NUMA node”.
