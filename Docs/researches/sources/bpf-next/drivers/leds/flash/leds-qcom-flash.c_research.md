# Research: sources/bpf-next/drivers/leds/flash/leds-qcom-flash.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-qcom-flash.c`
- Purpose: Qualcomm PMIC flash-module driver supporting multiple hardware generations (3-channel and 4-channel variants), multi-channel logical LEDs, thermal/current budgeting, LED flash class, and V4L2 external strobe.
- Important symbols/configuration: `struct qcom_flash_data` owns regmap fields, a shared current budget (`total_ma`), hardware type/revision, enabled-channel mask, and V4L2 handles. `struct qcom_flash_led` represents one logical LED that may span multiple channels. Key logic lives in `update_allowed_flash_current()`, `set_flash_current()`, `set_flash_timeout()`, `set_flash_strobe()`, and `qcom_flash_register_led_device()`.
- Dependencies/integration: platform driver matched by `"qcom,spmi-flash-led"`; parent regmap and a `reg` base address are mandatory. The driver dynamically selects `reg_field` layouts based on subtype registers and revision. Child nodes describe channel membership through `led-sources` and current/time limits.
- Risks/study notes: this is the most policy-heavy driver here. It temporarily rewrites thermal-threshold registers to estimate safe current before each strobe/torch allocation, then restores them; any failure in that path can affect subsequent safety behavior. The remove/release loops index `v4l2_flash[leds_count]` before decrement, which looks off-by-one against the incremented registration count. Channel IDs are 1-based in DT but converted to 0-based internally.
