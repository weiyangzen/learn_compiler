# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sp_commands.c

Source group: `group-002622-0175b7612983`
Grouped report: `Docs/researches/groups/group-002622-0175b7612983_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sp_commands.c`
- Purpose: builds concrete slow-path firmware commands for PF-level operations, especially PF start/stop/update and tunnel configuration updates.
- Important symbols: `qed_sp_init_request()` stamps CID/cmd/protocol into the SPQ entry and sets completion handling; `qed_sp_destroy_request()` frees or returns partially built entries; `qed_sp_pf_start()`, `qed_sp_pf_update()`, `qed_sp_pf_update_stag()`, `qed_sp_pf_update_ufp()`, `qed_sp_pf_stop()`, `qed_sp_pf_update_tunn_cfg()`, and `qed_sp_heartbeat_ramrod()` are the exported command constructors.
- Tunnel handling: helpers like `qed_tunn_clss_to_fw_clss()`, `qed_set_pf_update_tunn_mode()`, `qed_set_tunn_cls_info()`, `qed_set_tunn_ports()`, `qed_tunn_set_pf_start_params()`, and `qed_tunn_set_pf_update_params()` translate host tunnel policy into firmware ramrod fields and also update the driver’s cached `cdev->tunnel`.
- Dependencies: uses SPQ transport from `qed_sp.h`, tunnel/hardware register helpers from `qed_hw.h`, status block helpers from `qed_int.h`, DCBX update logic from `qed_dcbx.h`, and SR-IOV VF tunnel update fallback via `qed_vf_pf_tunnel_param_update()` for VFs.
- Integration role: this file is the policy layer between generic SPQ transport and firmware ABI payloads. It prepares the PF’s event ring, consolidation queue addresses, multi-function tagging, UFP behavior, tunnel classification/ports, and personality-specific startup state before posting.
- Risks: several operations update host software state and hardware state in close succession. `qed_sp_pf_update_tunn_cfg()` posts firmware update first and only then programs hardware tunnel mode/ports locally; failures after partial state updates can leave software/hardware/firmware briefly inconsistent. Personality fallback to `PERSONALITY_ETH` on unknown values avoids hard failure but can mask configuration bugs.
- Study notes: `qed_sp_pf_start()` is the best entry point for understanding bootstrapping: it shows how SPQ CID, EQ/ConsQ PBLs, tagging, tunnel config, SR-IOV VF counts, and HSI versioning are assembled into one firmware command.
