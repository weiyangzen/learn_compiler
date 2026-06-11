# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td028ttec1.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td028ttec1.c`
- Purpose: SPI DRM panel driver for the Toppoly TD028TTEC1, programming a JBT controller with 9-bit SPI words.
- Important symbols/configuration: many `JBT_REG_*` definitions model the controller register map; low-level helpers `jbt_ret_write_0`, `jbt_reg_write_1`, and `jbt_reg_write_2` serialize command/data words over SPI.
- Core behavior: `td028ttec1_prepare()` performs a full register init script: wake from deep standby, disable quad mode, enable rails/output, exit sleep, then program display modes, booster/opamp/VCOM/gamma/clock/blanking/asw timing. `enable()/disable()/unprepare()` map to display on/off and sleep/power-down registers.
- Dependencies/integration: SPI mode 3, 9-bit words, OF backlight via `drm_panel_of_backlight()`, fixed 480x640 DRM mode and bus flags.
- Integration role: classic controller-driver style file with almost all behavior expressed as direct register transactions.
- Risks/study notes: initialization uses a shared `ret` accumulator pattern, so later writes are skipped after the first failure; comments explicitly note some bus-edge assumptions may disagree with datasheet and need real-hardware verification.
