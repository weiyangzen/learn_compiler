# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_com.h

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com.h`
- Purpose: public interface for the EFA communication layer and the in-memory admin/AENQ/EQ state it manages.
- Key symbols/configuration: `struct efa_com_admin_queue`, `efa_com_admin_sq/cq`, `efa_com_aenq`, `efa_com_mmio_read`, `efa_com_dev`, `efa_com_eq`, handler typedefs, queue state bits `EFA_AQ_STATE_*`, and exported functions such as `efa_com_admin_init()`, `efa_com_cmd_exec()`, `efa_com_eq_init()`, `efa_com_dev_reset()`.
- Dependencies/integration: bridges hardware ABI headers (`efa_admin_*`, `efa_regs_defs.h`) to the driver’s higher-level code in `efa_main`/`efa_verbs`.
- Risks/study notes: the header intentionally exposes substantial mutable transport state, including raw `void *` device pointers and the opaque completion-context pool fields; queue state, semaphore throttling, and completion matching are tightly coupled to the implementation in `efa_com.c`, so external users must treat these structs as transport internals rather than generic helpers.
