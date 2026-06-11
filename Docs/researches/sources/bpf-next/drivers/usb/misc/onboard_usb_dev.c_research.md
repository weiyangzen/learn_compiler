# Research: sources/bpf-next/drivers/usb/misc/onboard_usb_dev.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev.c`
- Purpose: combined platform driver and USB device driver for discrete onboard USB peripherals/hubs that require board-level power, reset, clock, and suspend coordination.
- Important symbols/config: `struct onboard_dev`, regulator/clock/reset sequencing in `onboard_dev_power_on()`/`onboard_dev_power_off()`, sysfs knob `always_powered_in_suspend`, USB5744 SMBus helpers, and the large USB device ID table used by `onboard_dev_usbdev_driver`.
- Dependencies: regulators, optional clock, GPIO reset line, OF matching data from `onboard_usb_dev.h`, USB device-driver registration, role-neutral USB device matching by DT node presence, workqueues, and optional I2C access for Microchip USB5744 hubs.
- Integration role: the platform side owns the physical power domain and a list of currently bound USB child devices; the USB side discovers matching enumerated devices with DT nodes, links them back to the platform device, and adds sysfs cross-links.
- Risks: platform remove must carefully drop the mutex before `device_release_driver()` because USB disconnect paths re-enter list removal; `_find_onboard_dev()` falls back to a `peer-hub` phandle and returns probe deferral if platform probe is racing; suspend power-off decisions depend on walking tracked USB descendants and wakeup state.
- Study notes: this is not a normal function driver for the USB devices themselves; it is board plumbing that keeps onboard peripherals powered and bindable while deferring functional ownership to other USB drivers.
