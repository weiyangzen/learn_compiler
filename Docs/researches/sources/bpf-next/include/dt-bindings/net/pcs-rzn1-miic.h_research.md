# Research: sources/bpf-next/include/dt-bindings/net/pcs-rzn1-miic.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/net/pcs-rzn1-miic.h`
Purpose: port-selection constants for the RZN1 MIIC internal connection matrix. Important symbols: `MIIC_*_PORT` values for GMAC, RTOS, SERCOS, EtherCAT, switch, and HSR ports. Dependencies/integration: used by DT to describe internal Ethernet port routing options. Risks/study notes: the comment explicitly says valid combinations come from the datasheet; this header only names endpoints and does not validate legal matrices.
