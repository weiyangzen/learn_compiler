# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/main.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/main.c`
Purpose: mac80211 glue for the Prism54 common layer. Important symbols: `p54_ops`, lifecycle hooks (`p54_start/stop`, `p54_add/remove_interface`, `p54_config`, `p54_set_key`, `p54_flush`, `p54_get_survey`), beacon TIM rewriting, multicast filter prep, and common object lifecycle (`p54_init_common()`, `p54_register_common()`, `p54_unregister_common()`, `p54_free_common()`). Integration role: maps mac80211 callbacks into firmware commands exposed by `fwio.c`, manages `p54_common` state, queue statistics, interface mode, beacon template uploads, and hardware feature flags. Risks/study notes: many paths assume single active non-monitor interface and serialize via `conf_mutex`; beacon handling is firmware-specific, and crypto offload degrades to software when key slots run out or firmware behavior is unsafe.
