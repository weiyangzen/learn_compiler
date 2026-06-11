# Research: sources/bpf-next/drivers/net/usb/pegasus.c

Source group: `group-002709-dbbd9dcec761`
Grouped report: `Docs/researches/groups/group-002709-dbbd9dcec761_research.md`

## `sources/bpf-next/drivers/net/usb/pegasus.c`
- Purpose: standalone USB Ethernet driver for ADMtek Pegasus/Pegasus II-class adapters, implementing raw USB URB handling, EEPROM/MII access, MAC setup, multicast/WoL, and periodic carrier polling.
- Important symbols/config: `get_registers()/set_registers()/set_register()` are the USB control primitives; `__mii_op()` and `read_mii_word()/write_mii_word()` expose PHY access; `read_eprom_word()`/`get_node_id()`/`set_ethernet_addr()` derive MAC state; `read_bulk_callback()` and `pegasus_start_xmit()` handle bulk RX/TX; `check_carrier()` schedules periodic MII link checks instead of trusting interrupt status alone.
- Dependencies: depends on local ABI/types in `pegasus.h`, Linux MII helpers, raw URBs/tasklets/delayed work, and USB endpoint helpers. Unlike `usbnet`-based drivers, it owns queueing and packet buffer lifetime directly.
- Integration role: supports a broad table of legacy Pegasus variants with model-specific GPIO/PHY quirks. Probe allocates URBs, resets the MAC, optionally runs Pegasus II setup, probes PHY, registers netdev, and starts background carrier polling.
- Risks: many paths ignore or only log control-transfer failures; RX resubmission recovery relies on tasklets and flag bits; link handling is split across MII polling and interrupt URB stats, with explicit comment that some interrupt link bits lie; module parameter `devid` mutates the supported device tables at init time, which is flexible but unusual.
- Study notes: separate Pegasus I vs II paths matter, especially `setup_pegasus_II()` and chip-specific RX length extraction. This driver is a good example of pre-`usbnet` style direct USB NIC management.
