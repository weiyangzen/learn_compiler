# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.h`
- **Purpose:** Central register map and public port API for mv88e6xxx port blocks.
- **Key symbols:** Large set of `#define`s for status/MAC/VLAN/policy/LED/EPC fields; prototypes for all exported port helpers; `mv88e6xxx_port_setup_leds()` is compile-time stubbed out when `CONFIG_NET_DSA_MV88E6XXX_LEDS` is disabled.
- **Dependencies/integration:** Included by most mv88e6xxx submodules; ties software behavior directly to register layout and product IDs such as `MV88E6XXX_PORT_SWITCH_ID_PROD_*`.
- **Risks:** Shared bit positions are overloaded between families (`SPEED_200` vs `SPEED_1000`, CMODE values differing on 6185), so call sites must use the right family helper rather than raw macros.
- **Study notes:** Treat this as the hardware contract for `port.c`; product ID, CMODE, and MAC control macros explain most family-specific branches there.
