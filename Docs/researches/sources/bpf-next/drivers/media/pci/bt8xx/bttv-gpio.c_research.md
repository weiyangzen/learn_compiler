# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-gpio.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-gpio.c`
- Purpose: implements the newer internal “bttv-sub” bus plus synchronized GPIO accessors for bttv-based subdrivers.
- Important symbols/config: `bttv_sub_bus_type`; subdevice lifecycle helpers `bttv_sub_add_device`, `bttv_sub_del_devices`, `bttv_sub_register`, `bttv_sub_unregister`; GPIO helpers `bttv_gpio_inout`, `bttv_gpio_read`, `bttv_gpio_write`, `bttv_gpio_bits`.
- Dependencies: relies on `bttvp.h` for `struct bttv`, MMIO helpers `btread`/`btwrite`, and `gpio_lock`.
- Integration role: lets sibling/child drivers bind by name prefix on a private bus, and provides the lock-protected backend used by driver core, IR, and legacy GPIO API wrappers.
- Risks: driver matching is prefix-based (`strncmp(dev_name, wanted, len)`), so ambiguous names could bind unexpectedly. `bttv_gpio_write` is not lock-protected, unlike mask-based helpers, so callers must avoid racing raw writes with bitfield updates.
- Study notes: this is the preferred GPIO interface; `bttv-if.c` is explicitly legacy.
