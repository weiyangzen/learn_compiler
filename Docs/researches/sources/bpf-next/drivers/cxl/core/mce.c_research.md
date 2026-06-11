# Research: sources/bpf-next/drivers/cxl/core/mce.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/mce.c`
- Registers a machine-check notifier that handles aliasing for CXL cache-backed mappings. When an MCE hits a usable physical address, it tries to offline the corresponding SPA cache alias page as well.
- The main logic is `cxl_handle_mce()`: validate MCE usability, locate the owning memdev endpoint, translate SPA to alias SPA with `cxl_port_get_spa_cache_alias()`, and invoke `memory_failure()` plus `set_mce_nospec()` on the alias PFN.
- Integration is through `devm_cxl_register_mce_notifier()`, which installs the notifier in `cxl_memdev_state_create()` and unregisters it with a devm action.
- Risks/study notes: the handler does nothing unless the alias resolves to a valid PFN, so missing alias metadata degrades silently to standard MCE handling; its scope is limited to alias-page offlining, not full CXL event decoding.
