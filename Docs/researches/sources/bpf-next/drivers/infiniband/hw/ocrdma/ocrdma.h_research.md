# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma.h`
- Purpose: primary internal header for the Emulex `ocrdma` RoCE driver, defining device attributes, queue/resource objects, object wrappers, and many small helpers.
- Important symbols: version/description strings; `struct ocrdma_dev_attr`, `ocrdma_dev`, `ocrdma_cq`, `ocrdma_qp`, `ocrdma_srq`, `ocrdma_pd`, `ocrdma_mr`, `ocrdma_ucontext`; resource managers like `ocrdma_pd_resource_mgr`; helper accessors and CQE inspection helpers.
- Dependencies: RDMA core, IB address helpers, PCI, locking primitives, `be_roce.h`, and `ocrdma_sli.h`.
- Integration role: central shared data-model header across all `ocrdma` implementation files and likely across NIC/RDMA firmware message code.
- Risks: very broad header surface with many cross-subsystem couplings; ABI-like CQE flag interpretation helpers assume hardware bit layout from unseen headers. `ocrdma_get_asic_type()` lazily reads PCI config into cached state, so call ordering may matter.
- Study notes: unlike `mthca`, this driver is Ethernet/RoCE-oriented, so AH resolution, SGID locking, VLAN/PFC state, and AIC stats are first-class device fields.
