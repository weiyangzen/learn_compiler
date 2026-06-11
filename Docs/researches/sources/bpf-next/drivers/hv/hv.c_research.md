# Research: sources/bpf-next/drivers/hv/hv.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv.c`
- Purpose: low-level Hyper-V runtime support for posting hypervisor messages and managing SynIC per-CPU pages, interrupts, and CPU-offline cleanup for VMBus.
- Key symbols/config: singleton `hv_context`; `hv_post_message()` hypercall wrapper; page helpers `hv_alloc_page()`/`hv_free_page()`; SynIC lifecycle `hv_synic_alloc()`, `hv_synic_init()`, `hv_synic_cleanup()`, and hypervisor/paravisor split helpers; CPU retargeting in `hv_pick_new_cpu()`.
- Dependencies/integration/risk/study notes: integrates with `connection.c`/`channel_mgmt.c` through message posting, NUMA CPU maps, and `vmbus_channel_set_cpu()`; confidential-VM and paravisor branches materially change page allocation/mapping paths; CPU offline can fail if channels cannot be rebound or pending SynIC event bits do not drain.
