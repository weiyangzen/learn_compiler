# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb.c`
- Purpose: binds the MT7663 USB variant, provides USB register I/O helpers, and handles USB probe/disconnect/suspend/resume.
- Important symbols: `mt7663u_rr/wr/rmw/copy` translate register and bulk memory accesses into vendor USB control requests; `mt7663u_probe()` clones `mt7615_ops`, overrides `ops->stop`, resets the device, initializes USB core state, powers firmware on if needed, allocates MCU/data queues, then calls `mt7663_usb_sdio_register_device()`.
- Integration role: shares most TX datapath and hardware init with SDIO through `usb_sdio.c`; only control-path transport and probe/PM differ here.
- Dependencies: uses `mac.h`, `mcu.h`, `regs.h`, common mt76 USB helpers, and `mt7663u_mcu_init()/mt7663u_mcu_power_on()` from `usb_mcu.c`.
- Risks: USB control paths are serialized by `usb_ctrl_mtx`; probe power-on logic depends on interpreting `MT_CONN_ON_MISC` correctly and sets `MT76_STATE_POWER_OFF` for restart handling later.
- Study notes: compare with SDIO to see how the same chip family shares reg maps and MAC logic across very different buses.
