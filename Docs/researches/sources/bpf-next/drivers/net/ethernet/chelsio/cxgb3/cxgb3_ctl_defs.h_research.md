# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ctl_defs.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ctl_defs.h`
- Purpose: shared control-plane definitions for querying adapter/offload capabilities and setting up RDMA/iSCSI related resources.
- Important symbols/configuration: control opcode enum (`GET_*`, `ULP_ISCSI_*`, `RDMA_*`), and payload structs like `tid_range`, `mtutab`, `iff_mac`, `iscsi_ipv4addr`, `ddp_params`, `adap_ports`, `ulp_iscsi_info`, `rdma_info`, `rdma_cq_op`, `rdma_cq_setup`, `rdma_ctrlqp_setup`, `ofld_page_info`, `ch_embedded_info`.
- Dependencies: `net_device`, `pci_dev`, and whatever control path dispatches these opcodes.
- Integration role: protocol between core driver/offload users and management clients inside the kernel stack, not a userspace ioctl ABI.
- Risks/study notes: opcode numbers are fixed ABI-like values for internal control dispatch, so renumbering is dangerous; several structs contain raw pointers, confirming this interface is kernel-internal rather than userspace-safe.
