# Research: sources/bpf-next/drivers/nvme/host/fabrics.h

Source group: `group-002932-010bf508973f`
Grouped report: `Docs/researches/groups/group-002932-010bf508973f_research.md`

## `sources/bpf-next/drivers/nvme/host/fabrics.h`
- Purpose: shared declarations/constants for NVMe-oF host support. It defines controller option bitmasks, option storage, transport registration ABI, and a few inline helpers used by core and transport drivers.
- Important symbols/configuration: queue/reconnect defaults (`NVMF_DEF_QUEUE_SIZE`, `NVMF_DEF_RECONNECT_DELAY`, `NVMF_DEF_CTRL_LOSS_TMO`, `NVMF_DEF_FAIL_FAST_TMO`); `enum` option bits like `NVMF_OPT_TRANSPORT`, `NVMF_OPT_TLS`, `NVMF_OPT_CONCAT`; `struct nvmf_ctrl_options` holds parsed controller creation state; `struct nvmf_transport_ops` is the registration contract for Fabrics transports.
- Dependencies: includes networking headers and relies on types/constants from broader NVMe headers (`NVMF_NQN_SIZE`, `nvme_ctrl`, request helpers, queue map enums). The header is part of the ABI between the common fabrics layer and specific transports.
- Integration role: inline helpers encapsulate common policy: `nvmf_ctlr_matches_baseopts` filters existing controllers for reconnect/reuse logic, `nvmf_ctrl_subsysnqn` chooses visible subsystem NQN, `nvmf_complete_timed_out_request` converts timed-out started requests into host-aborted completions, `nvmf_nr_io_queues` totals requested queue classes, and `nvmf_get_virt_boundary` currently reports no extra DMA boundary constraint.
- Risks: option bits are treated as masks throughout parsing/validation, so adding new options requires consistent updates across token tables, allowed/required masks, and cleanup paths. `nvmf_ctlr_matches_baseopts` intentionally excludes deleting/dead controllers; callers must not assume it matches broader semantic equality.
- Study notes: this header is small but important for understanding the Fabrics control plane ABI. Read it before `fabrics.c` to decode option masks and transport responsibilities.
