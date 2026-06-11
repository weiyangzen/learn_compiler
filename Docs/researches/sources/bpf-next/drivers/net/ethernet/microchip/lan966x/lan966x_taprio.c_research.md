# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_taprio.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_taprio.c`
- Purpose: TAPRIO/TAS offload implementation. It validates schedules, allocates GCL entries, computes base times, programs hardware TAS lists, and tears schedules down.
- Important symbols/configuration: limits like `LAN966X_TAPRIO_NUM_GCL`, `LAN966X_TAPRIO_ENTRIES_PER_PORT`, cycle-time bounds, list-state enum `LAN966X_TAPRIO_STATE_*`, `lan966x_taprio_find_list()`, `lan966x_taprio_gcl_setup()`, `lan966x_taprio_new_base_time()`, and `lan966x_taprio_speed_set()`.
- Dependencies: TC TAPRIO offload structs, QSYS TAS registers, PHC time via `lan966x_ptp_gettime64()`, and per-port speed changes from port bring-up.
- Integration role: provides the TSN gate-control backend used from `lan966x_tc.c` and updated during link-speed changes, so schedule correctness depends on both TC configuration and current port speed.
- Risks/study notes: shutdown logic polls state transitions but always returns `0`, so timeout/failure is not surfaced; GCL allocation is global across ports and reconstructed by walking active hardware lists, which makes concurrent reconfiguration sensitive; base-time adjustment follows hardware guidance (`>= current + 2 * cycle_time`) instead of blindly trusting user base time.
