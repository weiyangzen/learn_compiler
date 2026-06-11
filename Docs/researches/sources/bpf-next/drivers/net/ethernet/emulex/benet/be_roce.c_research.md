# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/be_roce.c

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_roce.c`
- Purpose: glue layer between the benet NIC driver and an external RoCE/`ocrdma` driver.
- Important symbols/configuration: global `ocrdma_drv`, adapter registry `be_adapter_list`, mutex `be_adapter_list_lock`; exported registration API `be_roce_register_driver` / `be_roce_unregister_driver`; per-adapter hooks `be_roce_dev_add/remove/shutdown`; internal `_be_roce_dev_add/_remove`.
- Dependencies: depends on `be_roce_supported(adapter)` and adapter fields populated by `be_main.c` such as MSI-X vectors, doorbell mappings, MAC, netdev, and PCI info. ABI compatibility is enforced by `BE_ROCE_ABI_VERSION` from `be_roce.h`.
- Integration role: allows the NIC side to publish enough device state (`struct be_dev_info`) for RoCE queue/interrupt setup, while preserving loose coupling through callback registration rather than a hard link-time dependency.
- Risks: global singleton `ocrdma_drv` means only one RoCE driver instance/ABI is supported; adapter list correctness depends on lock discipline and balanced add/remove. ABI mismatch simply disables RoCE initialization, so feature loss can be silent except for logs.
- Study notes: read this together with `be_roce.h` and the `be_roce_dev_*` call sites in `be_main.c`. The key detail is that the NIC driver owns adapter discovery and resource publication, while the RoCE driver owns actual RDMA device creation.
