# Research: sources/bpf-next/net/mac80211/mesh_plink.c

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh_plink.c`
Purpose: mesh peer-link management (MPM) state machine. It processes self-protected mesh peering frames, allocates neighbor STA entries, negotiates capability/rate state, manages timers/retries, and updates MBSS protection settings when peers establish or drop.

- Important symbols:
  - `enum plink_event` plus `mplstates[]` / `mplevents[]` define the FSM vocabulary.
  - `mesh_plink_frame_tx()` constructs OPEN/CONFIRM/CLOSE action frames and appends mesh/security/capability IEs, including HT/VHT/HE/EHT.
  - `mesh_plink_timer()` handles retry, confirm timeout, and holding timeout transitions.
  - `mesh_plink_open()`, `mesh_plink_deactivate()`, `mesh_plink_block()`, `mesh_plink_fsm()` are the operational control points.
  - `mesh_sta_info_get()` / `mesh_neighbour_update()` tie beacon/action parsing to STA creation and initial capability learning.
  - `mesh_set_short_slot_time()` and `mesh_set_ht_prot_mode()` recompute BSS-wide PHY protection mode from established peers.
- Dependencies/configuration:
  - Relies on mesh config (`auto_open_plinks`, retry/confirm/holding timers, power mode, RSSI threshold, security mode).
  - Uses station capability parsing helpers for HT/VHT/HE/EHT and rate-control update hooks.
  - Suppresses kernel-side peering if `user_mpm` or authenticated mesh security delegates management to userspace.
- Integration role:
  - `mesh_rx_plink_frame()` is the RX entrypoint for peer management actions.
  - Established peers feed routing/power-save subsystems; deactivation flushes routes via `mesh_path_flush_by_nexthop()`.
  - `mesh_neighbour_update()` also releases buffered PS traffic based on peer beacons/probe responses.
- Risks:
  - FSM correctness depends on matching LLID/PLID and exact IE lengths; malformed or reordered exchanges are dropped or closed.
  - Timer logic explicitly handles races with concurrent state changes; this area is fragile under concurrency.
  - Userspace-managed peering and secure-mesh paths intentionally avoid kernel STA auto-allocation, so behavior changes significantly with config.
  - AIDs are allocated by scanning all local STAs; exhaustion or stale AID visibility would impact PS/TIM behavior.
- Study notes:
  - Read `mesh_plink_get_event()` and `mesh_plink_fsm()` together; they encode most protocol behavior.
  - Track where BSS change flags are returned; peer establishment affects beaconing, HT protection, slot timing, and power-save state.
