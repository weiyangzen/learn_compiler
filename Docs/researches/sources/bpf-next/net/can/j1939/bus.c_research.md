# Research: sources/bpf-next/net/can/j1939/bus.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/bus.c`
- Purpose: internal ECU/address cache manager for J1939. It maintains NAME-based ECU objects, address mappings, reference counts, delayed address-claim commit timers, and local-ECU usage counts.
- Important symbols: `struct j1939_ecu` lifetime is `kref`-managed; `j1939_ecu_map_locked()` and `j1939_ecu_unmap_locked()` maintain `priv->ents[addr]`; `j1939_ecu_timer_start()` schedules 250 ms claim confirmation; `j1939_name_to_addr()` resolves usable source/destination addresses; `j1939_local_ecu_get/put()` track locally used SAs/NAMEs.
- Integration role: backing store for address-claim logic and for transport/socket decisions about whether an SA is local. `priv->ents[].nusers` is read elsewhere to set local-source/local-destination flags.
- Concurrency/lifetime: `priv->lock` guards ECU list and address table; mapping holds an extra ECU ref while active; claim timer takes and drops another ref. `__j1939_ecu_release()` removes the ECU from the list and drops the parent `j1939_priv` reference.
- Risks/study notes: mapping and `nusers` counters are subtly coupled. `j1939_local_ecu_get/put()` increment both address-table and ECU-local user counts, so transport behavior depends on balanced calls from socket bind/release. Unmap helpers no-op for non-unicast or already-unmapped ECUs.
