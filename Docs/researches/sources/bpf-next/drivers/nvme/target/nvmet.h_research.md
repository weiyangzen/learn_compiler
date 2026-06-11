# Research: sources/bpf-next/drivers/nvme/target/nvmet.h

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/nvmet.h`
- Purpose: central NVMe target core header. It defines the object model for namespaces, controllers, queues, ports, subsystems, requests, reservation state, transport ops, and the cross-file API used by transport and backend implementations.
- Important symbols/configuration: `struct nvmet_ns`, `nvmet_ctrl`, `nvmet_sq`, `nvmet_cq`, `nvmet_port`, `nvmet_subsys`, `nvmet_req`, `nvmet_fabrics_ops`; feature gates for `CONFIG_NVME_TARGET_AUTH`, `CONFIG_NVME_TARGET_TCP_TLS`, `CONFIG_NVME_TARGET_PASSTHRU`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_BLK_DEV_INTEGRITY`; queue and namespace limits such as `NVMET_MAX_QUEUE_SIZE`, `NVMET_NR_QUEUES`, `NVMET_MAX_NAMESPACES`; passthrough, ANA, PR, TLS, and auth helpers are all surfaced here.
- Dependencies: Linux block layer, configfs, xarray/radix tree/kfifo, NVMe core headers, DMA mapping, PCI, crypto/auth types, and integrity/T10 PI types. The header also assumes transport modules supply `nvmet_fabrics_ops`.
- Integration role: every provided `.c` file plugs into these interfaces. `passthru.c` uses passthrough-related fields and helper stubs, `pci-epf.c` implements PCI transport callbacks in `nvmet_fabrics_ops`, `pr.c` fills out persistent reservation APIs, and `rdma.c`/`tcp.c` are transport backends that populate `nvmet_req` and call `nvmet_req_init/complete`.
- Risks: this file exposes many concurrency-sensitive fields with mixed locking models (`mutex`, `spinlock`, `percpu_ref`, RCU, completions, semaphores). Misuse of helper APIs can break lifetime rules, especially for `nvmet_req`, PR per-controller refs, async events, and queue/controller teardown.
- Study notes: useful anchors are `nvmet_fabrics_ops` for transport contracts, `nvmet_req` for request lifecycle, `nvmet_pr*` declarations for reservation plumbing, and the inline helpers for queue/controller config (`nvmet_cc_*`, `nvmet_ctrl_mdts`, `nvmet_use_inline_bvec`).
