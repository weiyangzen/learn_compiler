# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_switch.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_switch.c`
- Purpose: AF-side default eswitch/LBK switching path for CGX-mapped PFs/VFs when representor mode is off.
- Important symbols: `rvu_switch_enable_lbk_link()` programs TL2 so TX MCAM rules can forward to the loopback channel; `rvu_switch_install_rx_rule()` rewrites default unicast RX rules to ignore channel; `rvu_switch_install_tx_rule()` adds DMAC-based TX-to-LBK rules; `rvu_switch_enable()` allocates MCAM entries and chooses between classic switch rules vs representor rules.
- Dependencies: AF/NIX/NPC helpers from `rvu.h`, especially `rvu_get_pfvf`, `rvu_get_nix_blkaddr`, `rvu_mbox_handler_npc_install_flow`, `rvu_nix_tx_tl2_cfg`, and resource alloc/free mailbox handlers.
- Integration role: owns AF-managed LBK-based forwarding between wire-facing PFs/VFs. `rvu_switch_update_rules()` is called later when a PF/VF becomes initialized and needs its deferred rules reinstalled.
- Risks: RX rule installation silently skips uninitialized PF/VFs, relying on later `rvu_switch_update_rules()` to recover. `rvu_switch_update_rules()` ignores return codes from reinstall helpers. Failure cleanup is centralized in `rvu_switch_enable()`, but inner helpers do not do local rollback.
- Study notes: unlike representor mode, this path mostly reuses AF-installed default RX unicast rules and adds one explicit TX MCAM rule per PF/VF.
