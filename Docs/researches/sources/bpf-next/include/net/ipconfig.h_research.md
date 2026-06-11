# Research: sources/bpf-next/include/net/ipconfig.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ipconfig.h`
Tiny early-boot IP autoconfiguration header exporting global initdata-ish state (`ic_myaddr`, `ic_gateway`, `ic_servaddr`, root server/path) and protocol-selection bits (`IC_BOOTP`, `IC_RARP`, `IC_USE_DHCP`). It depends only on basic Linux types and integrates with boot-time IP/NFS-root configuration rather than runtime networking subsystems. Main risk is that this is global mutable boot state with minimal abstraction; study consumers to understand lifecycle and whether values are set manually versus protocol-derived.
