# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_mfg_comm.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_mfg_comm.h`
- Purpose: manufacturing/VPD constants, card-type taxonomy, and helper macros shared across the Brocade stack.
- Key symbols/config: manufacturing versions and sizes, `enum` card types like `BFA_MFG_TYPE_CNA10P*` and `BFA_MFG_TYPE_PROWLER_*`, mezzanine detector `bfa_mfg_is_mezz`, GPIO-derived property macro `bfa_mfg_adapter_prop_init_gpio`, and packed `struct bfa_mfg_vpd`.
- Dependencies/integration: includes `bfa_defs.h` and relies on external `BFI_ADAPTER_*` macros from other headers; used when turning raw manufacturing/VPD data into adapter capabilities.
- Risks/study notes: `bfa_mfg_adapter_prop_init_gpio()` intentionally falls through from `CB_GPIO_TTV` into the two-port case; all VPD/manufacturing fields are effectively firmware/flash ABI, so lengths and tags are stability-sensitive.
