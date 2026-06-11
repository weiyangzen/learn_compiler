# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_idc.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_idc.c`
- Purpose: bridges the LAN driver to RDMA/IDC consumers by creating auxiliary devices for the core function and for RDMA-enabled vports, exporting reset/vport-control hooks, and forwarding IDC events.
- Important symbols: `idpf_idc_init` dispatches to device ops; `idpf_plug_core_aux_dev` and `idpf_plug_vport_aux_dev` allocate/register `auxiliary_device`s; `idpf_idc_vport_dev_ctrl` and `idpf_idc_request_reset` are exported entry points for auxiliary drivers; `idpf_idc_issue_reset_event` and `idpf_idc_vdev_mtu_event` notify bound RDMA drivers.
- Dependencies/integration: uses `ida` for unique aux IDs, `pci_get_drvdata` to recover `idpf_adapter`, `virtchnl2_create_vport` flags to detect RDMA-capable vports, and `adapter->dev_ops.idc_init` plus `adapter->cdev_info`/`vdev_info` shared state.
- Risks/study notes: both plug helpers assign `adev->name` to a stack buffer (`char name[...]`), which is a likely lifetime bug if the auxiliary core keeps the pointer; vport bringup/down loops keep the last error only; `idpf_unplug_aux_dev` assumes callers have already stopped users of `adev`.
