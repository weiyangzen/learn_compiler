# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov.h

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov.h`
- Purpose: shared SR-IOV/back-channel interface for `qlcnic` 83xx PF/VF support.
- Important symbols: back-channel message ABI types `qlcnic_bc_hdr` and `qlcnic_bc_payload`; transaction state structs `qlcnic_bc_trans`, `qlcnic_trans_list`; VF/PF state containers `qlcnic_vf_info`, `qlcnic_back_channel`, `qlcnic_sriov`, `qlcnic_vport`, `qlcnic_resources`; enums for back-channel commands, transaction states, VF states, and VLAN modes.
- Dependencies: includes `linux/pci.h`, `linux/types.h`, and core driver definitions from `qlcnic.h`. Endian-dependent bitfield layout in `qlcnic_bc_hdr` is part of the wire format between PF and VF.
- Integration role: acts as the common contract for `qlcnic_sriov_common.c` and `qlcnic_sriov_pf.c`, plus any core driver code that needs SR-IOV setup, VF management, or mailbox/back-channel entrypoints.
- Risks: `qlcnic_bc_hdr` uses C bitfields inside an endian split struct, so compiler/layout assumptions matter; most state is mutable and concurrency-heavy (`work_struct`, `completion`, spinlocks, mutexes), so callers must respect locking rules from the `.c` files.
- Study notes: `qlcnic_sriov_enable_check()` is the main cheap gate; the `#ifdef CONFIG_QLCNIC_SRIOV` block cleanly stubs PF-only helpers when SR-IOV is disabled at build time.
