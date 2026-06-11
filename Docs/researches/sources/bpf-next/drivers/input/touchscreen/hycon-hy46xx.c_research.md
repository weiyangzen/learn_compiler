# Research: sources/bpf-next/drivers/input/touchscreen/hycon-hy46xx.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hycon-hy46xx.c`
- Purpose: HYCON HY46xx I2C touchscreen driver with MT reporting plus a sizable sysfs-backed register-tuning surface.
- Important symbols: checksum-checked 0x44-byte report parser in `hycon_hy46xx_isr()`, `hycon_hy46xx_attribute` metadata/macros for generic sysfs show/store, and parameter/default loading helpers.
- Dependencies/integration: 8-bit regmap, single `vcc` regulator, optional reset GPIO, `linux,keycodes`-free MT input, device properties for threshold/filter/gain defaults, and sysfs groups.
- Risks/study notes: sysfs writes directly modify controller registers with simple range checks only; probe performs a long reset path (`msleep(1000)`) if reset GPIO exists; checksum covers a device-defined length field from the packet.
