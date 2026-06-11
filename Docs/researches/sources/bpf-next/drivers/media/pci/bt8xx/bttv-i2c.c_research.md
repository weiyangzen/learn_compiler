# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-i2c.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-i2c.c`
- Purpose: implements both software bit-banged I2C and bt878 hardware-assisted I2C transport, plus convenience helpers for probing EEPROM/tuner/audio chips.
- Important symbols/config: module params `i2c_debug`, `i2c_hw`, `i2c_scan`, `i2c_udelay`; bit-bang hooks `bttv_bit_setscl/setsda/getscl/getsda`; hardware transfer path `bttv_i2c_xfer`; public helpers `bttv_I2CRead`, `bttv_I2CWrite`, `bttv_readee`, `init_bttv_i2c`, `fini_bttv_i2c`.
- Dependencies: Linux I2C core, `wait_event_interruptible_timeout` on `btv->i2c_queue`, IRQ-delivered `BT848_INT_I2CDONE`, and `tveeprom_read`.
- Integration role: probe path calls `init_bttv_i2c`; the main IRQ handler signals `i2c_done`; card/tuner/audio/IR subdevices hang off `btv->c.i2c_adap`.
- Risks: hardware I2C completion depends on interrupt delivery and shared state `btv->i2c_done`; timeout/error handling collapses to `-EIO`, so diagnosis is coarse. The bus scan issues zero-length receives, which is probe-style legacy behavior and hardware-specific.
- Study notes: distinguish bt848 software I2C from bt878 hardware I2C. `btv->i2c_rc` gates most higher-level probe helpers, so failed adapter init effectively disables dependent features.
