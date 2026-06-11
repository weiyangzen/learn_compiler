# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.h`
- Purpose: public API and data-model header for DPNI objects.
- Important symbols/configuration: capability flags (`DPNI_OPT_*`), pool association modes, IRQ constants, error handling enums/structs, buffer layout controls, queue and destination types, statistics union, link config/state structs, distribution/FS/QoS configuration structs, congestion/taildrop structs, and PTP single-step configuration.
- Dependencies: includes `dpkg.h` because classification keys are part of the public DPNI programming model.
- Integration role: this header defines the stable software contract consumed by DPAA2 Ethernet, switch, and AF_XDP code when they need to configure firmware-backed network interfaces.
- Risks/study notes: many APIs are documented as “allowed only when DPNI is disabled”, but the header only documents that rule; runtime enforcement is elsewhere. The header is also heavily firmware-semantic: queue destinations, flow IDs, key sizes, and congestion settings map closely to MC object behavior rather than generic netdev abstractions.
