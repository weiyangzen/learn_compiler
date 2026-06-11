# Research: sources/bpf-next/include/linux/arm_ffa.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arm_ffa.h`
- Purpose: FF-A transport ABI and kernel bus/device model for firmware partitions, direct/indirect messaging, memory sharing/lending, notifications, and partition discovery.
- Important symbols: FF-A function IDs (`FFA_*`, `FFA_FN64_*`, `FFA_FN_NATIVE`), error/version encodings, `struct ffa_device`, `struct ffa_driver`, `struct ffa_partition_info`, memory-descriptor structs (`ffa_mem_region*`), operation tables (`ffa_info_ops`, `ffa_msg_ops`, `ffa_mem_ops`, `ffa_cpu_ops`, `ffa_notifier_ops`, `ffa_ops`), and helpers like `ffa_emad_size_get()` / `ffa_mem_desc_offset()`.
- Dependencies/integration: builds on SMCCC IDs, device model, UUIDs, scatterlists, and `CONFIG_ARM_FFA_TRANSPORT`; acts as the contract between the transport core and FF-A client drivers.
- Risks/study notes: this is ABI-sensitive. Structure layout, version-conditioned fields (`impdef_val`, `ep_mem_offset`), and 32-bit vs 64-bit call selection matter. Miscomputing offsets or flags will break shared-memory handoff across VM/secure-world boundaries.
