# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.c

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.c`
Purpose: generic PHY framework for b43. It selects the PHY backend, normalizes PHY/radio register access, manages reset/channel/RF state, and schedules TX power maintenance.

Important symbols/configuration:
- `b43_phy_allocate/free/init/exit` are the backend lifecycle entry points; backend selection is by `phy->type` and build-time `CONFIG_B43_PHY_*`.
- Register access wrappers (`b43_phy_*`, `b43_radio_*`) enforce MAC-suspended access discipline and PCI write-flush throttling via `writes_counter`.
- Lock helpers `b43_radio_lock/unlock` and `b43_phy_lock/unlock` coordinate with firmware/MAC state.
- Reset and tuning helpers: `b43_phy_put_into_reset`, `b43_phy_take_out_of_reset`, `b43_switch_channel`, `b43_software_rfkill`, `b43_phy_force_clock`.
- TX power path: `b43_phy_txpower_check`, `b43_phy_txpower_adjust_work`, `b43_phy_shm_tssi_read`.
- Generic analog switch helper: `b43_phyop_switch_analog_generic`.

Dependencies/integration:
- Depends on all visible PHY-family headers plus `b43.h`/`main.h`.
- Called extensively from `main.c` during attach/init/start/config, especially for backend selection, reset sequencing, RF kill, channel changes, and periodic maintenance.

Risks:
- Correctness relies on backend ops completeness; `b43_phy_init` directly calls required callbacks like `switch_analog`, `software_rfkill`, `init`, `switch_channel`.
- `b43_switch_channel` has a visible `FIXME` for 40 MHz channel cookie signaling, so channel-width-sensitive firmware state may be incomplete.
- Access wrappers rely on runtime discipline (`assert_mac_suspended`) rather than compile-time guarantees.

Study notes:
- This file is the abstraction layer between `main.c` and per-PHY implementations. Trace any PHY behavior through the ops table first, then through these wrappers.
- The MAC-suspend requirement is central: many register access bugs will surface only under debug builds via `dump_stack()`.
