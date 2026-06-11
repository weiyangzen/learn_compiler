# Research: sources/bpf-next/drivers/virt/acrn/acrn_drv.h

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/acrn_drv.h`
- Purpose: shared internal header for the ACRN Hypervisor Service Module.
- Important symbols/config: core structs `acrn_vm`, `acrn_ioreq_client`, `vm_memory_region_op`, `vm_memory_region_batch`, `vm_memory_mapping`, `acrn_ioreq_buffer`, `acrn_ioreq_range`; limits like `ACRN_MEM_MAPPING_MAX`, `ACRN_INVALID_VMID`; prototypes for VM, MM, ioreq, ioeventfd, and irqfd subsystems.
- Dependencies: public `<linux/acrn.h>`, miscdevice infrastructure, and hypercall wrappers from `hypercall.h`.
- Integration role: defines in-kernel ABI between HSM source files and documents the ownership/locking model for VM state and I/O request clients.
- Risks: many fields are concurrency-sensitive (`rwlock_t`, `mutex`, `spinlock_t`, waitqueues, workqueues); misuse can break VM lifecycle or I/O dispatch; fixed-size `regions_mapping[256]` bounds mapping cache capacity.
- Study notes: comments are strong and worth reading; they explain the hypervisor-facing data structures and how HSM caches GPA-to-kernel mappings.
