# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_fw.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_fw.h`
- Purpose: firmware/driver ABI contract for the `ionic` RDMA device: identifiers, flags, status translation, queue formats, admin command payloads, CQE/EQE parsing, and stats descriptors.
- Important symbols: `ionic_mrid()`/`ionic_mrid_index()`, `to_ionic_mr_flags()`, `to_ionic_qp_flags()`, `ionic_to_ib_status()`, `to_ionic_qp_type()`, `to_ionic_qp_state()`. These are the primary semantic bridges between Linux RDMA verbs and firmware fields.
- ABI-critical structs: `ionic_v1_cqe`, `ionic_v1_wqe`, admin request structs like `ionic_admin_create_qp`, `ionic_admin_mod_qp`, and `ionic_v1_admin_wqe`. The `__packed` qualifiers plus `static_assert(sizeof(...) == ...)` show strict wire-format stability requirements.
- Queue encoding helpers: CQE color/error/type/QID extractors, v1/v2 opcode enums, and WQE sizing helpers such as `ionic_v1_send_wqe_max_sge()` and `ionic_v1_recv_wqe_min_size()`. These are consumed directly by datapath and control-path code.
- Dependencies/integration: includes `rdma/ib_verbs.h` because most conversions target `IB_*` enums and access flags. Also exposes event/stat layouts used by async event and stats code.
- Risks: mixed endianness is everywhere (`__be*`, `__le*`); several helper return values encode policy, not just format translation; the v2 opcode support is partial here, so readers should not assume fully separate v2 queue layouts.
- Study notes: this header is the best entry point for understanding device-visible formats before reading `ionic_datapath.c` or control-path code.
