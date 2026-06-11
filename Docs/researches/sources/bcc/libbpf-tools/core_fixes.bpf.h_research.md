# Research: sources/bcc/libbpf-tools/core_fixes.bpf.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/core_fixes.bpf.h`
- Purpose/role: CO-RE compatibility shim for kernel field/type/API drift across many subsystems.
- Key points: notable helpers include `get_task_state`, `get_gendisk`, `has_block_rq_completion`, `get_disk`, `renamedata_has_*`, `has_kfree/has_kmem_alloc*`, `get_sock_ident`, `get_inet_sock_*`, and `cfs_rq_get_nr_running_or_nr_queued`; each is backed by minimal preserve-access-index shadow structs. Study note: this header is central integration glue for many probes, so understanding its compatibility branches is prerequisite to understanding why the individual tools can target multiple kernel generations.
