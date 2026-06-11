# Research: sources/bpf-next/net/bluetooth/Makefile

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/Makefile`
- Purpose: Bluetooth subsystem build composition.
- Important symbols/configuration: `obj-$(CONFIG_BT) += bluetooth.o`, `obj-$(CONFIG_BT_6LOWPAN) += bluetooth_6lowpan.o`, and conditional object lists for optional features.
- Dependencies: Kconfig symbols drive object inclusion.
- Integration role: Defines the final module/object boundaries: core Bluetooth is aggregated into `bluetooth.o`; 6LoWPAN builds as separate `bluetooth_6lowpan.o`.
- Risks: Feature-specific source may compile only under certain configs; missing symbol issues are often configuration-driven here.
- Study notes: `aosp.o`, `coredump.o`, `eir.o`, `ecdh_helper.o`, and codec support all land in core `bluetooth.o` when enabled.
