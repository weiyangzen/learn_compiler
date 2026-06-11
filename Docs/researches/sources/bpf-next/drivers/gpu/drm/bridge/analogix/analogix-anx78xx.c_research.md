# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.c`
- Purpose: DRM bridge driver for ANX7808/781x SlimPort transmitters. It manages multi-page I2C/regmap access, power/reset GPIOs, DP AUX, EDID, HDMI-in to DP-out setup, and HPD/training interrupts.
- Important symbols/configuration: `struct anx78xx`, `struct anx78xx_platform_data`, per-chip I2C address tables, `anx78xx_poweron()/poweroff()`, `anx78xx_rx_initialization()`, `anx78xx_tx_initialization()`, `anx78xx_dp_link_training()`, bridge hooks, and threaded IRQ handlers.
- Dependencies: Linux I2C/regmap/regulator/GPIO/IRQ APIs; DRM bridge/connector/AUX/EDID helpers; register definitions from the local Analogix headers.
- Integration role: probe allocates a DRM bridge, creates five dummy I2C clients for register pages, validates chip ID, requests HPD and interrupt GPIO IRQs, then exposes a DisplayPort connector through `drm_dp_aux`.
- Risks: `anx78xx_start()` overwrites the return from its initial power-up register write before checking it, so an early failure can be lost; `poweron()/poweroff()` ignore regmap write failures entirely; mode validation hardcodes a simple `154000` kHz ceiling; many hardware sequences rely on magic delays and reserved-bit writes.
- Study notes: EDID is cached until HPD-loss; HPD plug events can power the chip up lazily; HDMI input detection in `anx78xx_handle_hdmi_int_1()` is what actually kicks off DP link training.
