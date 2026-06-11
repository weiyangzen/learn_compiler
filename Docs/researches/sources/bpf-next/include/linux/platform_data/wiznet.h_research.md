# Research: sources/bpf-next/include/linux/platform_data/wiznet.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/wiznet.h`
Purpose: WIZnet Ethernet platform data and bus-size macros. Key symbols: `struct wiznet_platform_data { link_gpio, mac_addr }`, configurable `CONFIG_WIZNET_BUS_SHIFT`, and direct-bus size macros. Integration role is wiring link GPIO/MAC address and adapting bus window sizes to board address-shift configuration. Risks/study: `CONFIG_WIZNET_BUS_SHIFT` changes MMIO aperture size macros globally.
