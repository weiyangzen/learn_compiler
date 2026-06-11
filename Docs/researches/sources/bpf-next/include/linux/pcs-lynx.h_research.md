# Research: sources/bpf-next/include/linux/pcs-lynx.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pcs-lynx.h`
Public constructor/destructor header for the Lynx PCS implementation used with phylink.

- Important symbols/configuration:
  - Factory APIs: `lynx_pcs_create_mdiodev(struct mii_bus *bus, int addr)` and `lynx_pcs_create_fwnode(struct fwnode_handle *node)`.
  - Teardown API: `lynx_pcs_destroy(struct phylink_pcs *pcs)`.

- Dependencies:
  - Includes `linux/mdio.h` and `linux/phylink.h`; consumers operate at the phylink PCS abstraction layer and can instantiate from either MDIO addressing or firmware-node discovery.

- Integration role:
  - Acts as the external attachment point for MAC/SoC drivers that need a Lynx PCS backend but should only depend on the generic `phylink_pcs` interface.

- Risks:
  - Header exposes no error semantics or ownership rules beyond create/destroy naming; callers need implementation knowledge for lifetime and failure handling.
  - Two construction paths imply potentially different discovery/configuration sources; misuse of the wrong path could miss platform-specific metadata.

- Study notes:
  - This is a narrow façade; the interesting behavior is in the implementation and in phylink callbacks, not here.
  - The API shape mirrors other PCS helpers in this manifest, which suggests a common pattern across Ethernet PCS providers.
