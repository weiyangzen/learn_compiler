# Research: sources/bpf-next/drivers/gpu/drm/bridge/parade-ps8622.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/parade-ps8622.c`
- Purpose: Parade PS8622/PS8625 eDP-to-LVDS bridge driver with optional internal PWM backlight control.
- Important symbols/config: `struct ps8622_bridge` stores downstream panel bridge, optional 1.2V regulator, sleep/reset GPIOs, backlight device, and configured/current lane counts. `ps8622_send_config()` is a long sequence of page-relative I2C writes that programs the chip.
- Core flow: probe discovers downstream bridge, optional regulator, sleep/reset GPIOs, lane count from device ID plus DT override, optional internal backlight, then adds the LVDS bridge. `pre_enable()` sequences power, sleep, reset timing using datasheet windows, sends the full register configuration, and marks the bridge enabled. `post_disable()` powers down with required delays.
- Dependencies/integration: raw I2C page addressing (`client->addr + page`), DRM bridge chaining, optional Linux backlight framework, OF `lane-count` and `use-external-pwm`.
- Risks: configuration is mostly hardcoded magic values; any I2C failure collapses to `-EIO` without granular recovery; attach uses `ps8622->bridge.encoder` instead of the passed `encoder`, which works only if bridge state is already set as expected.
- Study notes: the power-sequencing comments are detailed and worth reading. This file mixes transport-bridge setup and panel-backlight control in one driver.
