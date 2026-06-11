# Research: sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx.h

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx.h`
- Purpose: shared private header for VSC73xx transports/core.
- Important symbols: `VSC73XX_MAX_NUM_PORTS`, `struct vsc73xx_portinfo` for dual PVID tracking, `struct vsc73xx` as the main device state, `struct vsc73xx_ops` bus callbacks, `struct vsc73xx_bridge_vlan` as the software VLAN DB mirror, and probe/remove/shutdown declarations.
- Dependencies/integration: included by both transport wrappers and the core file; `vsc73xx->priv` points back to the transport-specific container.
- Risks: comments note that some chips expose a different CPU-port numbering model, while visible core code hard-codes `CPU_PORT 6`; that cross-file assumption is something to verify when studying chip variants. The software VLAN list explicitly excludes tag_8021q VLANs.
- Study notes: this header explains why VLAN state is duplicated in software: bridge VLAN filtering mode and DSA tag_8021q mode maintain separate PVID concepts.
