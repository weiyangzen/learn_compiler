# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.c`
- Purpose: ENIC port-profile management for dynamic vNICs and SR-IOV VFs, translating netlink VF/port operations into firmware provisioning commands.
- Important symbols: `enic_is_valid_pp_vf()` validates `PORT_SELF_VF` vs SR-IOV VFs; `enic_set_port_profile()` builds a `vic_provinfo` TLV payload containing profile name, MAC, UUIDs, and OS type; handler table `enic_pp_handlers[]` dispatches `PREASSOCIATE`, `PREASSOCIATE_RR`, `ASSOCIATE`, and `DISASSOCIATE`.
- Dependencies: uses `ENIC_PP_BY_INDEX`, VF-proxy devcmd macro, hidden `vic_provinfo_*` builders, `vnic_dev_init_prov2`, `vnic_dev_enable2`, `vnic_dev_deinit`, and MAC add/del commands.
- Integration role: backs `ndo_set_vf_port`, `ndo_get_vf_port`, and some MAC-setting flows in `enic_main.c`; software state lives in `struct enic_port_profile` entries in `enic->pp`.
- Risks/study notes: request processing is stateful and rollback-sensitive; `restore_pp` indicates whether previous profile state should be restored after failure; correctness depends on matching firmware async completion states with software profile bookkeeping.
