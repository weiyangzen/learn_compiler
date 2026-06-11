# Research: sources/bpf-next/drivers/input/keyboard/iqs62x-keys.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/iqs62x-keys.c`
- Purpose: input subdriver for Azoteq IQS62x sensors, mapping proximity/hysteresis/hall/wheel events to keys and switches.
- Important symbols/config: `iqs62x_keys_parse_prop()` consumes `linux,keycodes` and optional child nodes `hall-switch-north/south`; `iqs62x_keys_init()` unmasks only needed event bits depending on product number; notifier `iqs62x_keys_notifier()` translates event bitmap plus interval changes into `EV_KEY`/`EV_SW`.
- Dependencies/integration: sits on top of `iqs62x_core`, `regmap`, and a blocking notifier chain; behavior varies by chip (`IQS620/621/622` vs `IQS624`).
- Risks/study notes: wheel events are edge-like and the driver synthesizes a release immediately after a changed interval; initialization both configures hardware masks and reports initial switch state, so missed reset notifications could desynchronize masks after device reset.
