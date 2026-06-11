# Research: sources/bpf-next/arch/powerpc/platforms/pseries/ibmebus.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/ibmebus.c`
- Purpose: IBM eBus infrastructure for OF-described GX/eBus adapters, including its own bus type, DMA ops, irq helpers, sysfs probe/remove controls, and OF platform-device instantiation.
- Important symbols/config: built around fake parent `ibmebus_bus_device` and exported `ibmebus_bus_type`. Auto-probes devices matching `IBM,lhca` and `IBM,lhea`; drivers can also trigger device creation for their own OF match tables via `ibmebus_register_driver()`.
- Dependencies/integration: integrates with OF platform devices, Linux bus/driver model, irqdomain mapping, and simple DMA ops that mostly identity-map kernel virtual addresses.
- Risks/study notes: DMA implementation is minimal and assumes direct kernel-accessible memory; `DMA_ATTR_MMIO` is rejected. Manual sysfs `probe`/`remove` operate on OF paths and can dynamically instantiate/unregister devices.
