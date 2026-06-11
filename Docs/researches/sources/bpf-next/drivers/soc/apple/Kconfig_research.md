# Research: sources/bpf-next/drivers/soc/apple/Kconfig

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/Kconfig`
- Purpose: Apple SoC submenu for mailbox, RTKit, SART, and tunable support.
- Important symbols/configuration: `APPLE_MAILBOX`, `APPLE_RTKIT`, `APPLE_SART`, and hidden `APPLE_TUNABLE`; `APPLE_RTKIT` depends on `APPLE_MAILBOX`.
- Dependencies: `ARCH_APPLE` or `COMPILE_TEST`, with mailbox additionally depending on `PM`.
- Integration role: exposes the common Apple infrastructure layers used by peripheral drivers.
- Risks/study notes: `APPLE_TUNABLE` is tristate but has no prompt, so it is selected indirectly elsewhere.
