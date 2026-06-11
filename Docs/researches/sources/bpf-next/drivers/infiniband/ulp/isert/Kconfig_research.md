# Research: sources/bpf-next/drivers/infiniband/ulp/isert/Kconfig

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/isert/Kconfig`
- Purpose: build-time configuration for the iSER target module.
- Important symbols/configuration: `CONFIG_INFINIBAND_ISERT` is tristate, titled “iSCSI Extensions for RDMA (iSER) target support”, and depends on `INET`, `INFINIBAND_ADDR_TRANS`, `TARGET_CORE`, and `ISCSI_TARGET`.
- Integration role and notes: enabling this option builds the target-side transport in `drivers/infiniband/ulp/isert`. Dependency set shows it is tied to the kernel target stack rather than libiscsi initiator code.
