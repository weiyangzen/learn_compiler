# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/p2p.h

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/p2p.h`
- Purpose: minimal public header for the P2P NOA update interface.
- Important symbols: forward declarations for `struct ath10k_vif` and `struct wmi_p2p_noa_info`; exported functions `ath10k_p2p_noa_update()` and `ath10k_p2p_noa_update_by_vdev_id()`.
- Dependencies: relies on `struct ath10k` being visible to includers for the by-vdev-id prototype, but keeps this header lightweight by forward-declaring only what it needs.
- Integration role: exposes the P2P NOA update hook to firmware event handling and MAC/vif code without leaking implementation details.
- Risks/study notes: very thin ABI surface; behavior and locking rules live entirely in `p2p.c`.
