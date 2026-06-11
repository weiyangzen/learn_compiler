# Research: sources/bpf-next/include/linux/lcd.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/lcd.h`
Defines the LCD class abstraction: power constants, `struct lcd_ops`, `struct lcd_device`, optional platform hooks, and registration/unregistration APIs. Locking rules are documented inline: `ops_lock` protects `ops`, `update_lock` serializes `set_power()`, and drivers usually self-manage any extra locking for getters.

This sits alongside backlight/display class code and standardizes driver/user interaction via `struct device`. Risk/study points are the concurrency contract around driver unload (`ops == NULL`) and the deprecated intermediate power states, which new code should avoid.
