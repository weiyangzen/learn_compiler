# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/t4fw_ri_api.h

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/t4fw_ri_api.h`
- Purpose: firmware RDMA interface ABI for Chelsio T4/T5/T6: opcodes, flags, resource messages, queue work-request formats, TPTE layout, INIT/FINI/TERMINATE messages, and bitfield macros.
- Key symbols/configuration: enums `fw_ri_wr_opcode`, `fw_ri_wr_flags`, `fw_ri_res_type/op`; structs `fw_ri_res_wr`, `fw_ri_rdma_write_wr`, `fw_ri_send_wr`, `fw_ri_rdma_read_wr`, `fw_ri_fr_nsmr_wr`, `fw_ri_wr`, and all `FW_RI_*` bit macros.
- Dependencies/integration: consumed directly by `qp.c` and `t4.h`; all queue builders fill these wire structs with explicit endianness conversion before passing them to firmware.
- Risks/study notes: this is strict wire-format code, so field sizing, ordering, and `len16` math are ABI-critical; many permission/address fields are bit-packed rather than typed; flexible-array payload variants (`IMMD`, `ISGL`, `DSGL`) are central to queue wrap logic and easy places for sizing mistakes.
