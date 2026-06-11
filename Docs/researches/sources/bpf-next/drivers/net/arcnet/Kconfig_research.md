# Research: sources/bpf-next/drivers/net/arcnet/Kconfig

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/Kconfig`
- **Purpose:** ARCNET feature/configuration menu, split between packet formats and chipset/bus drivers.
- **Important configuration:** `ARCNET` top-level symbol; protocol modules `ARCNET_1201`, `ARCNET_1051`, `ARCNET_RAW`, `ARCNET_CAP`; hardware backends `ARCNET_COM90xx`, `COM90xxIO`, `RIM_I`, `COM20020` plus ISA/PCI/PCMCIA variants.
- **Dependencies/integration:** `ARCNET` depends on `NETDEVICES` and legacy buses; `ARCNET_COM20020` additionally depends on `LEDS_CLASS`.
- **Risks:** Core ARCNET alone is not enough; at least one hardware backend is needed, and protocol modules determine actual encapsulation support.
- **Study notes:** The menu separates link-layer packet formats from hardware chipsets, matching the protocol-map architecture in `arcnet.c`.
