# Research: sources/bpf-next/include/linux/dev_printk.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/dev_printk.h`
- Purpose: device-scoped printk helper API and macro layer.
- Important symbols/config: core emitters (`dev_printk_emit`, `_dev_err`, etc.), message indexing wrappers, `dev_<level>` macros, `dev_dbg` dynamic-debug selection, `*_once`, `*_ratelimited`, `dev_WARN*`, and probe-error helpers `dev_err_probe` / `dev_warn_probe`.
- Dependencies/integration: integrates printk, dynamic debug, ratelimiting, device naming/driver strings, and compile-time `dev_fmt()` customization.
- Risks/study notes: macro expansion path matters. `dev_printk()` bypasses `dev_fmt()`, while `dev_err()`-style macros apply it. Debug output semantics vary across `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, and `VERBOSE_DEBUG`. Rate-limited debug uses both descriptor enablement and ratelimit state.
