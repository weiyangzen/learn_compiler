# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/iwl-mei.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/iwl-mei.h`
- Purpose: public API and protocol-facing data structures for coordination between `iwlwifi` and the separate `iwlmei` module handling CSME/SAP interaction.
- Important symbols: extensive DOC blocks describing lifecycle/ownership model; `struct iwl_mei_nvm`, connection/collocation structs, cipher/auth enums, callback table `struct iwl_mei_ops`, and exported APIs such as `iwl_mei_get_nvm()`, `iwl_mei_get_ownership()`, register/unregister, netdev handoff, host association notifications, and power/MCC/RFKill updates.
- Dependencies: Ethernet/skbuff/802.11 Linux types and `CONFIG_IWLMEI`; the header also provides full static-inline stubs when MEI support is disabled.
- Integration role: formal cross-module contract allowing the Wi-Fi driver to obtain NVM and ownership from CSME, mirror association state, and share datapath packets with the management engine.
- Risks/study notes: ownership and RF-kill semantics are central and intentionally asymmetric; many APIs may sleep and must not be called from callbacks originating in `iwlmei`; the `struct iwl_mei_nvm` layout is explicitly coupled to SAP protocol layout, so field changes are ABI-sensitive.
