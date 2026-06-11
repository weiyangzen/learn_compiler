# Research: sources/bpf-next/include/net/bond_3ad.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bond_3ad.h`
Purpose: data model and API for bonding mode 802.3ad/LACP, including protocol PDUs, state-machine enums, per-port/per-aggregator state, statistics, and exported control hooks.

Important symbols/configuration: EtherType/timer constants (`PKT_TYPE_LACPDU`, `AD_TIMER_INTERVAL`, `AD_LACP_{SLOW,FAST}`), state enums for RX/periodic/mux/TX/churn machines, packed wire PDUs (`lacpdu_t`, `bond_marker_t` and headers), runtime structs (`aggregator_t`, `port_t`, `ad_bond_info`, `ad_slave_info`), and exported functions such as `bond_3ad_initialize()`, `bond_3ad_lacpdu_recv()`, `bond_3ad_state_machine_handler()`.

Dependencies: generic netdevice/skbuff/ethernet headers, bonding core forward declarations (`struct bonding`, `struct slave`, `struct ad_info`), RCU annotations, atomics, workqueues, and byte-order types.

Integration role: mode-specific engine behind bonding’s 802.3ad support. It plugs into the generic bonding layer via the exported init/bind/link-change/state-machine/statistics entry points and holds the protocol state that generic bonding does not understand.

Risks: packed protocol structs and many standard-derived state machines mean correctness depends on strict field layout and synchronized state transitions. `port_t` stores many timers/counters/state flags without type isolation, so races with work handlers are a likely failure surface. `#pragma pack` and `__ia64__` conditionals indicate architecture-sensitive layout concerns.

Study notes: separate protocol serialization (`lacpdu`, `marker`) from runtime coordination (`port`, `aggregator`). The enums map directly to 802.3ad clause state machines, so standard text likely mirrors these names closely.
