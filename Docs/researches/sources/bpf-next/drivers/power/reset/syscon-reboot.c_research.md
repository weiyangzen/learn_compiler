# Research: sources/bpf-next/drivers/power/reset/syscon-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/syscon-reboot.c`
Purpose: generic syscon restart driver with optional per-reboot-mode encoding.

Important symbols/config: core handler chooses register/mask/value either from match-data `struct reboot_data` or from DT `offset`/`reg`, `value`, `mask`; current match-data specialization exists for `google,gs101-reboot`. Optional DT `priority` overrides the default 192.

Dependencies/integration: syscon/regmap, restart notifier chain, reboot-mode enums from the notifier `mode` argument.

Risks/study notes: without match data, all restart modes collapse to one catchall encoding; legacy `reg` and `offset` compatibility is supported, which can hide binding drift.
