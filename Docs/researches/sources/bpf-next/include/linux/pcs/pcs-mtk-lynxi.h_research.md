# Research: sources/bpf-next/include/linux/pcs/pcs-mtk-lynxi.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pcs/pcs-mtk-lynxi.h`
MediaTek-specific Lynxi PCS creation API layered on phylink and regmap.

- Important symbols/configuration:
  - `mtk_pcs_lynxi_create(struct device *dev, struct fwnode_handle *fwnode, struct regmap *regmap, u32 ana_rgc3)`.
  - `mtk_pcs_lynxi_destroy(struct phylink_pcs *pcs)`.
  - `ana_rgc3` is an exposed configuration input; from this header alone it appears to be an SoC/register-programming parameter needed at construction time.

- Dependencies:
  - Includes `linux/phylink.h` and `linux/regmap.h`.
  - Uses firmware-node discovery plus direct register map access, indicating tighter SoC integration than the generic Lynx PCS API.

- Integration role:
  - Bridges phylink-facing MAC drivers to a MediaTek-specific PCS implementation that likely programs an embedded analog/digital block via regmap.

- Risks:
  - Constructor takes raw SoC-specific state (`ana_rgc3`), so callers must already know hardware programming context; this is less abstract than other PCS headers.
  - Because it returns `phylink_pcs *`, feature differences are hidden behind the generic interface; unsupported phylink operations would only be discoverable in the implementation.

- Study notes:
  - This looks like a vendor adaptation layer rather than a generic subsystem header.
  - The location under `include/linux/pcs/` distinguishes it from older flat headers and groups it with PCS-specialized helpers.
