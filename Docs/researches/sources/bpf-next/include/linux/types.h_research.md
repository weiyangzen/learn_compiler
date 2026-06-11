# Research: sources/bpf-next/include/linux/types.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/types.h`
- Purpose: central kernel type aliases and basic structural types beyond UAPI definitions.
- Important symbols/configuration: aliases for kernel scalar types (`size_t`, `ssize_t`, `pid_t`, etc.), 128-bit typedefs when supported, `dma_addr_t`/`phys_addr_t`, `atomic_t`/`atomic64_t`, common list/hlist structs, `struct callback_head`/`rcu_head`, function-pointer typedefs, and `struct rcuwait`.
- Dependencies: `uapi/linux/types.h`; many config gates for width and legacy UID support.
- Integration role: foundational type layer used almost everywhere in kernel code.
- Risks: some definitions intentionally vary with architecture/config (`dma_addr_t`, `phys_addr_t`, `atomic64_t`, `tracepoint_ptr_t` users elsewhere); include consumers must not assume fixed widths except where typedefs guarantee them.
- Study notes: this is not just scalar aliases; it also seeds common intrusive container types and RCU callback structure layout.
