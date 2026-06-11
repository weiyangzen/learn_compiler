# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_devcmd.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_devcmd.h`
Purpose: firmware command ABI definition: command encoding, command IDs, status/error enums, shared structures, filter TLVs, DEVCMD2 ring/result formats, and overlay/feature enums.
Important symbols/configuration: `_CMDC*` macros pack direction/flags/vNIC type/number. `enum vnic_devcmd_cmd` enumerates commands like `CMD_DEV_SPEC`, `CMD_NIC_CFG`, `CMD_NOTIFY`, `CMD_CAPABILITY`, `CMD_INITIALIZE_DEVCMD2`, `CMD_CQ_ENTRY_SIZE_SET`, etc. `struct vnic_devcmd`, `struct vnic_devcmd2`, and `struct devcmd2_result` define the MMIO/ring command transport ABI. Filter structs and TLVs underpin `vnic_dev_classifier()`.
Dependencies/integration: consumed heavily by `vnic_dev.c` and ENIC control-plane code; command numbers must match firmware.
Risks: this is effectively hardware/firmware ABI. Bit encodings, structure packing, and enum values must remain exact. Comments note overloaded command number `1` for old/new FW info.
Study notes: when studying ENIC feature setup, this file tells which behaviors are synchronous vs `NOWAIT`, which arguments are read/write, and which features are capability-probed first.
