# Research: sources/bpf-next/drivers/media/pci/bt8xx/dst_common.h

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_common.h`
- Purpose: shared state and capability definitions for DST frontend and CA code.
- Important symbols/config: type flags such as `DST_TYPE_HAS_TS188`, `DST_TYPE_HAS_FW_*`, `DST_TYPE_HAS_VLF`, feature flags like `DST_TYPE_HAS_CA`, GPIO/PIO constants, protocol constants (`GET_REPLY`, `ACK`, `FIXED_COMM`), and the central `struct dst_state`.
- Dependencies: DVB frontend core, bt878 bridge header, `dst_ca.h`.
- Integration role: this is the contract between `dst.c`, `dst_ca.c`, and the bt878 bridge integration. `struct dst_state` holds transport handles, tuning parameters, decoded status, firmware identity, buffers, and CA attachment.
- Risks: `struct dst_state` mixes frontend configuration, decoded runtime status, protocol buffers, and device identity; many fields are interpreted differently depending on `dst_type` and `type_flags`.
- Study notes: keep the meaning of `type_flags` separate from `dst_hw_cap`: the first mostly describes firmware/protocol behavior, the second advertised hardware features.
