# Research: sources/bpf-next/drivers/power/reset/reboot-mode.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/reboot-mode.c`
Purpose: shared reboot-mode core library that maps reboot command strings to platform-specific magic values.

Important symbols/config: scans DT properties prefixed by `mode-`; `get_reboot_mode_magic()` also retries after replacing space/comma/slash with `-`; exposes the supported modes under `/sys/class/reboot-mode/<driver>/reboot_modes`; provides `reboot_mode_register()` and devm wrappers.

Dependencies/integration: reboot notifier chain, OF property iteration, custom class `reboot-mode`, and backend-provided `write()` callback.

Risks/study notes: `register_reboot_notifier()` is not checked for failure; device/sysfs state and mode tables are built separately, so lifetime and cleanup paths are worth tracing when adding new backends.
