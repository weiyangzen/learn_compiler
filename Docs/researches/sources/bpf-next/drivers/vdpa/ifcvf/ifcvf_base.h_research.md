# Research: sources/bpf-next/drivers/vdpa/ifcvf/ifcvf_base.h

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/ifcvf/ifcvf_base.h`
Shared IFCVF definitions: constants for device IDs/BARs, MSI-X sharing modes, `struct vring_info`, live-migration register layout `struct ifcvf_lm_cfg`, core hardware state `struct ifcvf_hw`, and management/device wrapper structs. This header is the contract between `ifcvf_base.c` and `ifcvf_main.c`; it also defines the public helper surface for queue programming, config access, and feature negotiation. Study notes: `IFCVF_LM_BAR`, `IFCVF_MIN_VQ_SIZE`, and the split between provisioned `dev_features` and raw `hw_features` are central concepts.
