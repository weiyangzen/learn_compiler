# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.c`
- **Purpose:** Main per-port register programming layer for mv88e6xxx switches: link forcing, speed/duplex, CMODE, VLAN/FID/PVID, mirroring, flooding, pause, policy, EtherType, jumbo, rate limit, and monitor/locking controls.
- **Key symbols:** `mv88e6xxx_port_read/write/wait_bit()` wrap generic register access using `chip->info->port_base_addr`; family-specific helpers gate features by port number and chip model (`mv88e6341_*`, `mv88e6390*_*`, `mv88e6393x_*`); `mv88e6xxx_port_set_speed_duplex()` is the common MAC control encoder, except `mv88e6393x_port_set_speed_duplex()` which reimplements conflicting 2.5G/5G encodings.
- **Dependencies/integration:** Consumes bit definitions from `port.h`, generic bus ops from `chip.h`, global2 writes for monitor destination, hidden-register helpers from `port_hidden.c`, and cached `chip->ports[port].cmode` which SERDES code later consults. Many entry points are intended to be hung off `chip->info->ops`.
- **Risks:** Hardware capability checks are spread across many wrappers, so wrong port/model dispatch can silently return `-EOPNOTSUPP`/`-EINVAL`; CMODE state is cached in software and must stay consistent with hardware; 6393x errata handling forcibly disables EEE on SERDES ports.
- **Study notes:** Read by register-offset groups: status/MAC control first, then VLAN and forwarding state, then policy/EPC/priority mapping. The file is effectively the chip-family compatibility matrix for port features.
