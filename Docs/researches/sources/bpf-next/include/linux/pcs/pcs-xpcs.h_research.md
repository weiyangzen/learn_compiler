# Research: sources/bpf-next/include/linux/pcs/pcs-xpcs.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pcs/pcs-xpcs.h`
Main public helper API for Synopsys DesignWare XPCS blocks and compatible derivatives. It exposes IDs, AN mode constants, object conversion helpers, and constructors for both full `dw_xpcs` objects and `phylink_pcs` views.

- Important symbols/configuration:
  - AN mode macros: `DW_AN_C73`, `DW_AN_C37_SGMII`, `DW_2500BASEX`, `DW_AN_C37_1000BASEX`, `DW_10GBASER`.
  - Identification enums:
    - `enum dw_xpcs_pcs_id` for PCS identifiers, including native, NXP-specific, and generic Synopsys IDs.
    - `enum dw_xpcs_pma_id` for PMA variants, including native generations and vendor-specific IDs such as `WX_TXGBE_XPCS_PMA_10G_ID` and `MP_FBNIC_XPCS_PMA_100G_ID`.
  - `struct dw_xpcs_info` pairs PCS/PMA IDs.
  - Core APIs:
    - `xpcs_to_phylink_pcs()`
    - `xpcs_get_an_mode()`
    - `xpcs_config_eee_mult_fact()`
    - creators: `xpcs_create_mdiodev()`, `xpcs_create_fwnode()`, `xpcs_create_pcs_mdiodev()`
    - destroyers: `xpcs_destroy()`, `xpcs_destroy_pcs()`

- Dependencies:
  - Includes clocks, fwnode, MDIO, PHY, phylink, and base types, showing this helper spans firmware discovery, register-bus attachment, and phylink integration.

- Integration role:
  - Provides a reusable abstraction for Ethernet MAC drivers using Synopsys XPCS IP or compatible blocks, while still preserving access to the richer internal `dw_xpcs` object when needed.
  - Supports multiple discovery models and multiple silicon IDs, so it functions as both a hardware-ID normalization layer and a phylink PCS provider.

- Risks:
  - Mixed return types (`struct dw_xpcs *` vs `struct phylink_pcs *`) imply two ownership/usage layers; callers must choose the right constructor/destructor pair.
  - ID enums include both canonical “native” values and vendor-specific IDs; matching logic elsewhere must distinguish compatibility vs exact identity.
  - `xpcs_get_an_mode()` depends on `phy_interface_t`; unsupported interfaces likely fail outside this header, so callers need interface discipline.

- Study notes:
  - This is the richest PCS header in the set and likely the best entry point for understanding the project’s phylink/PCS abstraction pattern.
  - The explicit PMA/PCS ID tables suggest the implementation does runtime capability branching rather than relying on one fixed XPCS programming model.
