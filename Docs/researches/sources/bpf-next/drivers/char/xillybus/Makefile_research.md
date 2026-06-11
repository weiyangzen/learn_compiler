# Research: sources/bpf-next/drivers/char/xillybus/Makefile

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/Makefile`
- Purpose: build wiring for Xillybus components.
- Important symbols/config: `xillybus_class.o` under `CONFIG_XILLYBUS_CLASS`; `xillybus_core.o` under `CONFIG_XILLYBUS`; transport modules `xillybus_pcie.o`, `xillybus_of.o`, `xillyusb.o`.
- Dependencies/integration: reflects the layering: shared char-device class, shared PCIe/OF core, and a separate USB implementation.
