# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.h`
- Purpose: CN20K NPC public header. It defines subbank/resource metadata, MKEX/KPU firmware layout, CN20K parse-nibble constants, and the function surface exported by `npc.c`.
- Important symbols/config: `MKEX_CN20K_SIGN`, `MKEX_END_SIGN`, `MAX_NUM_BANKS`, `MAX_NUM_SUB_BANKS`, `MAX_SUBBANK_DEPTH`, `enum npc_dft_rule_id`, `struct npc_subbank`, `struct npc_priv_t`, `struct npc_mcam_kex_extr`, and `struct npc_cn20k_kpu_profile_fwdata`. `NPC_CN20K_PARSE_NIBBLE_*` and `NPC_CN20K_PARSE_NIBBLE_INTF_{RX,TX}` define the default parse-key composition.
- Dependencies: relies on shared NPC constants such as `MKEX_NAME_LEN`, `NPC_MAX_INTF`, `NPC_MAX_LT`, `struct cn20k_mcam_entry`, `struct npc_kpu_profile_adapter`, and `struct npc_lt_def_cfg` from other headers in the driver.
- Integration role: this header is the contract between CN20K NPC internals and the rest of the AF code. The packed MKEX/KPU structures are also firmware/blob-facing ABI definitions.
- Risks: hardware-facing bitfield and packed structures are layout-sensitive. `CN20K_SET_EXTR_LT` is defined twice identically, which is harmless but noisy and easy to miss during maintenance. `npc_priv_t.num_banks` is `const`, so initialization assumptions are fixed at compile time.
- Study notes: treat `struct npc_mcam_kex_extr` and `struct npc_cn20k_kpu_profile_fwdata` as binary formats, not just in-memory helpers.
