# Research: sources/bpf-next/drivers/base/pinctrl.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/pinctrl.c`
- Purpose: driver-core helper that acquires a device’s pinctrl handle and selects initial/default states before probe.
- Important symbols/config: `pinctrl_bind_pins()`, `dev->pins`, `PINCTRL_STATE_DEFAULT`, `PINCTRL_STATE_INIT`, and optional `PINCTRL_STATE_SLEEP` / `PINCTRL_STATE_IDLE` under `CONFIG_PM`.
- Dependencies/integration: sits on the probe path; uses devres (`devm_kzalloc`, `devm_pinctrl_get`, `devm_pinctrl_put`) and the pinctrl consumer API.
- Risks: error handling is intentionally permissive. Missing pinctrl/default/init states mostly degrade to success, but `-EPROBE_DEFER` and `-EINVAL` propagate. `dev->of_node_reused` short-circuits binding entirely, which matters for devices reusing another node’s firmware description.
- Study notes: study alongside probe flow in device core and pinctrl state naming conventions; this code is about policy, not pin controller mechanics.
