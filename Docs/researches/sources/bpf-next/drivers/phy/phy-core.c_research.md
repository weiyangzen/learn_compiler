# Research: sources/bpf-next/drivers/phy/phy-core.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-core.c`
- Purpose: the generic PHY framework core: provider registration, DT/non-DT lookup, object lifetime, runtime PM wrappers, and standard consumer operations like `phy_init()`, `phy_power_on()`, and `phy_configure()`.
- Important symbols: global framework state includes `phy_class`, `phy_provider_list`, `phys`, and `phy_ida`; major API surfaces are `phy_get()/phy_put()`, `of_phy_get()/of_phy_put()`, `phy_create()/phy_destroy()`, provider registration helpers, and operation wrappers such as `phy_validate()`.
- Dependencies/integration: tightly coupled to the device model, devres, OF phandles, runtime PM, regulators, debugfs, and module refcounting. This is the integration point every generic-PHY provider/consumer in this subset depends on.
- Risks/study notes: sequencing is largely caller-enforced. `phy_exit()` and `phy_power_off()` unconditionally decrement `init_count` / `power_count`, so misuse can underflow counts. `_of_phy_get()` collapses phandle parsing failure into `-ENODEV`, and several wrappers intentionally return `0` on `NULL` PHYs to support optional resources.
