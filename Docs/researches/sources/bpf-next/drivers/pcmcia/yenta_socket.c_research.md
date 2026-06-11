# Research: sources/bpf-next/drivers/pcmcia/yenta_socket.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/yenta_socket.c`
Main CardBus/Yenta bridge driver for PCI laptops and similar systems, handling CardBus and 16-bit cards, bridge resource allocation, IRQ probing/fallback polling, vendor-specific overrides, and socket registration. Important symbols are module parameters (`disable_clkrun`, `isa_probe`, `pwr_irqs_off`, `override_bios`), the CB/config/ExCA accessors, socket operations (`yenta_get_status`, `yenta_set_socket`, map setters), resource management (`yenta_allocate_resources`), interrupt paths, and the vendor `cardbus_type[]` dispatch used during PCI probe. Dependencies include `pccard_nonstatic_ops`, `i82365.h`, PCI/CardBus infrastructure, and quirk headers such as `ti113x.h`, `ricoh.h`, and `topic.h`. Risks/study notes: this is highly heuristic legacy code, especially around ISA IRQ probing and broken BIOS fixups; it will poll if IRQ setup fails, and mixed CardBus/16-bit handling means power and status logic depend on card type at runtime.
