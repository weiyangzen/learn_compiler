# Research: sources/bpf-next/drivers/media/i2c/adv748x/adv748x-core.c

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-core.c`
- Purpose: central ADV748X device driver handling regmap-per-page setup, ancillary I2C clients, device-tree endpoint parsing, reset/init register scripts, TX power sequencing, and subdevice bring-up/teardown.
- Important symbols/configuration: `struct adv748x_reg_value` and `adv748x_write_regs()` drive scripted init; `adv748x_default_addresses[]` defines all secondary page addresses; `adv748x_reset()` performs software reset, assigns page slave addresses, initializes HDMI/AFE cores, resets TXA/TXB, and sets initial datapath state; `adv748x_link_setup()` enforces valid internal routing and lane constraints.
- Dependencies/integration: depends heavily on `adv748x.h` helpers and on the sibling submodules (`adv748x_hdmi_init`, `adv748x_afe_init`, `adv748x_csi2_init`). It bridges the physical multi-page chip into multiple V4L2/media entities linked through the media graph and DT endpoints.
- Risks/study notes: client/regmap setup failure paths rely on later bulk cleanup rather than local unwind; many required-write sequences ignore intermediate readback; link-setup mutates TX lane counts depending on source path, so format/rate issues may actually stem from graph-link state rather than source config.
