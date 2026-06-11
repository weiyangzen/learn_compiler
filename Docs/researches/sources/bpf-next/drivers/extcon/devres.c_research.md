# Research: sources/bpf-next/drivers/extcon/devres.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/devres.c`
- Purpose: device-managed wrappers around extcon allocation, registration, and notifier lifecycle.
- Important symbols: `devm_extcon_dev_allocate/free/register/unregister()`, `devm_extcon_register_notifier()`, and `_all()` variants. These store teardown callbacks in generic devres records.
- Integration/deps: thin wrapper layer over `extcon_dev_allocate/register/free` and `extcon_register_notifier[_all]`.
- Risks/study notes: `devm_extcon_unregister_notifier()` and `_all()` call `devres_release()` with `devm_extcon_dev_match`, which matches only on `edev` and interprets the resource blob as `struct extcon_dev **` even though notifier resources are `struct extcon_dev_notifier_devres`. That works only because `edev` is the first field and ignores `id`/`nb`, so selective unregister correctness is fragile.
