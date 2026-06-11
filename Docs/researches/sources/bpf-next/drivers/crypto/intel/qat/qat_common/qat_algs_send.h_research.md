# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.h`
Declares the generic backlog and request wrapper structures used by all algorithm families. `qat_instance_backlog` holds a spinlocked pending list; `qat_alg_req` stores the firmware request pointer, destination ring, crypto async request, and backlog owner.

Its role is cross-cutting infrastructure for async submission. Study note: it includes `adf_transport_internal.h`, so higher layers gain direct dependency on private transport types rather than only the public transport API.
