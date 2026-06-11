# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.c

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.c`
- Purpose: VF representor implementation for switchdev SR-IOV mode, including HWRM VFR allocation/free, representor netdevice setup, representor TX/RX path glue, TC hookup, and devlink eswitch mode switching.
- Important symbols: `bnxt_vf_reps_create()`, `bnxt_vf_reps_destroy()`, `bnxt_vf_reps_alloc()`, `bnxt_vf_reps_free()`, `bnxt_vf_reps_open()`, `bnxt_vf_reps_close()`, `bnxt_get_vf_rep()`, `bnxt_vf_rep_rx()`, `bnxt_dl_eswitch_mode_get()`, `bnxt_dl_eswitch_mode_set()`, `bnxt_dev_is_vf_rep()`.
- Dependencies: compiled only with `CONFIG_BNXT_SRIOV`; depends on HWRM CFA VFR commands, devlink eswitch APIs, TC flower support from `bnxt_tc.h`, metadata dst muxing, and the PF’s VF state (`bp->pf.vf[...]`).
- Integration role: when the PF is in `DEVLINK_ESWITCH_MODE_SWITCHDEV`, each VF gets a representor netdevice backed by firmware CFA actions/codes. RX packets are mapped back from CFA code to representor netdev, while TX packets are muxed back to the PF lower device through `metadata_dst`.
- Risks: representor lifecycle is tightly coupled to PF open/close and firmware reset handling; `cfa_code_map` is published/unpublished manually to protect RX-path lookups; error paths must unwind both firmware VFR objects and registered netdevices.
- Study notes: there are two allocation planes to trace: kernel netdevices and firmware VFR handles. `bnxt_vf_reps_create()` does both for steady state, while `bnxt_vf_reps_alloc()/free()` only manipulate firmware resources during hot reset.
