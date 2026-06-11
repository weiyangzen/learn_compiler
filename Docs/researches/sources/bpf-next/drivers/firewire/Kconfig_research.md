# Research: sources/bpf-next/drivers/firewire/Kconfig

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/Kconfig`
- Purpose: build-time configuration menu for the FireWire stack, controller/storage/network/sniffer drivers, and several KUnit test targets.
- Important symbols/configuration: `CONFIG_FIREWIRE` is the root tristate and selects `CRC_ITU_T`; functional modules include `FIREWIRE_OHCI`, `FIREWIRE_SBP2`, `FIREWIRE_NET`, `FIREWIRE_NOSY`; test toggles include `FIREWIRE_KUNIT_UAPI_TEST`, `...DEVICE_ATTRIBUTE_TEST`, `...PACKET_SERDES_TEST`, `...SELF_ID_SEQUENCE_HELPER_TEST`, `...OHCI_SERDES_TEST`.
- Dependencies: top-level menu depends on `PCI || COMPILE_TEST`; specific drivers further depend on `FIREWIRE`, `PCI`, `SCSI`, `INET`, or `KUNIT`.
- Integration role: determines which object files from `drivers/firewire/Makefile` are linked and whether test code such as `device-attribute-test.c` is compiled into the core sources.
- Risks: the KUnit configs default on when `KUNIT_ALL_TESTS` is enabled, so test code can be built indirectly; `FIREWIRE` help text points to migration docs but no code-level compatibility layer exists here.
- Study notes: only `FIREWIRE_NOSY` does not depend on the main `FIREWIRE` stack; it is a separate older-hardware sniffer path.
