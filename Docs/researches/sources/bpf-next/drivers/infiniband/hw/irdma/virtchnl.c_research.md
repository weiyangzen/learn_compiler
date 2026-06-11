# Research: sources/bpf-next/drivers/infiniband/hw/irdma/virtchnl.c

Source group: `group-001994-20cb045b776d`
Grouped report: `Docs/researches/groups/group-001994-20cb045b776d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/virtchnl.c`
- Purpose: synchronous virtual-channel control plane for non-privileged functions, including version/capability negotiation, register-layout discovery, queue/vector mapping, and vport/HMC management.
- Important symbols/configuration:
  - Static translation tables: `vchnl_reg_map[]` and `vchnl_regfld_map[]` convert wire IDs into local register/mask indices.
  - Init/negotiation: `irdma_sc_vchnl_init()`, `irdma_vchnl_req_get_ver()`, `irdma_vchnl_req_get_caps()`, `irdma_vchnl_req_get_hmc_fcn()/put_hmc_fcn()`.
  - Register layout import: `irdma_vchnl_req_get_reg_layout()` populates `dev->hw_regs`, `hw_masks`, `hw_shifts`, and doorbell pointers.
  - Transport helpers: `irdma_alloc_vchnl_req_msg()`, `irdma_vchnl_req_send_sync()`, `irdma_vchnl_req_get_resp()`, response-size verification.
  - Vport/vector ops: `irdma_vchnl_req_add_vport()/del_vport()`, `irdma_vchnl_req_aeq_vec_map()`, `irdma_vchnl_req_ceq_vec_map()`.
- Dependencies/integration:
  - Depends on lower transport hooks like `ig3rdma_vchnl_send_sync()` and `ig3rdma_get_reg_addr()`.
  - Feeds discovered capabilities and register mappings back into `struct irdma_sc_dev`, which higher layers use for all MMIO/CQP operation.
  - Particularly important for VF/unprivileged operation paths and Gen3 vport/QoS setup.
- Risks:
  - All message exchange is serialized by `dev->vchnl_mutex`; failures here can block bring-up of the entire device function.
  - Register-layout parsing trusts remote IDs/offsets enough to write local pointer tables; malformed peer responses are guarded but still a high-value path.
  - The protocol only handles a small opcode set in `irdma_vchnl_req_verify_resp()`; unsupported/new responses fail hard.
- Study notes:
  - `dev->hw_attrs.uk_attrs.hw_rev` may be overridden by negotiated caps for non-privileged devices.
  - `IRDMA_DB_ADDR_OFFSET` and page-relative registers are handled specially when reconstructing MMIO addresses.
