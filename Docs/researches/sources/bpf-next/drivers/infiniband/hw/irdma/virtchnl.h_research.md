# Research: sources/bpf-next/drivers/infiniband/hw/irdma/virtchnl.h

Source group: `group-001994-20cb045b776d`
Grouped report: `Docs/researches/groups/group-001994-20cb045b776d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/virtchnl.h`
- Purpose: wire-format and API definition header for the virtchannel protocol used by `virtchnl.c`.
- Important symbols/configuration:
  - Protocol versioning: only `IRDMA_VCHNL_CHNL_VER_V2` is accepted (`MIN == MAX == V2`).
  - Opcode/version constants for `GET_VER`, `GET_HMC_FCN`, `GET_REG_LAYOUT`, `GET_RDMA_CAPS`, queue-vector map/unmap, add/del vport.
  - Register/register-field ID enums used to translate remote layout into local register indices.
  - Packed wire structs: `irdma_vchnl_op_buf`, `irdma_vchnl_resp_buf`, `irdma_vchnl_req_hmc_info`, `irdma_vchnl_resp_hmc_info`, `irdma_vchnl_rdma_caps`, `irdma_vchnl_reg_info`, `irdma_vchnl_reg_field_info`.
  - Driver-facing request wrappers: `irdma_vchnl_req`, `irdma_vchnl_req_init_info`.
- Dependencies/integration:
  - Includes `hmc.h` and `irdma.h`, and exposes the request APIs consumed by device bring-up and Gen3 GSI/vport flows.
  - Defines ABI/wire packing requirements that must stay synchronized with the peer implementation.
- Risks:
  - Packed structs and fixed opcode/version constants make compatibility strict; mismatches will surface as bring-up failures rather than graceful fallback.
  - `IRDMA_VCHNL_OP_GET_RDMA_CAPS_MIN_SIZE` is only `1`, so callers must still treat returned capability structs defensively.
- Study notes:
  - This header is effectively the contract between PF/privileged side and VF/unprivileged side; version gating is intentionally narrow.
  - The register-ID space includes entries not currently consumed by `virtchnl.c` (`IPCONFIG0`, `AEQITRMASK`, `CEQITRMASK`), which suggests forward/extensible layout support.
