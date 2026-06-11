# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpm.c

Source group: `group-003464-05153046f824`
Grouped report: `Docs/researches/groups/group-003464-05153046f824_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpm.c`
Purpose: generic USB Type-C Port Manager and USB PD policy engine. This file owns the attach/detach logic, PD messaging, power/data/VCONN role swaps, alternate mode discovery, PPS/SPR-AVS negotiation, and the glue to Linux Type-C, power-supply, and USB-PD capability registration.

Important symbols/configuration:
- `enum tcpm_state`, `enum tcpm_ams`, `enum vdm_states`: large explicit state machines for Type-C attach flow, PD Atomic Message Sequences, and VDM sequencing.
- `struct tcpm_port`: central runtime object; stores hardware hooks (`struct tcpc_dev *tcpc`), Type-C objects, negotiated roles/revisions, PDOs/VDOs, timers/work items, event flags, swap completions, PPS/SPR-AVS state, altmode state, and debug log buffers.
- Core entry points: `tcpm_register_port()`, `tcpm_unregister_port()`, `tcpm_tcpc_reset()`, `tcpm_cc_change()`, `tcpm_vbus_change()`, `tcpm_pd_receive()`, `tcpm_pd_transmit_complete()`, `tcpm_pd_hard_reset()`.
- Firmware/config parsing: `tcpm_fw_get_caps()`, `tcpm_fw_get_snk_vdos()`, `tcpm_fw_get_timings()`, `tcpm_fw_get_pd_revision()`. Visible properties include `source-pdos`, `sink-pdos`, `op-sink-microwatt`, `sink-vdos`, `pd-revision`, timing overrides, `slow-charger-loop`, `self-powered`, `new-source-frs-typec-current`.
- PD/altmode helpers: `tcpm_pd_data_request()`, `tcpm_pd_ctrl_request()`, `tcpm_pd_ext_msg_request()`, `tcpm_pd_svdm()`, `vdm_run_state_machine()`, `tcpm_register_partner_altmodes()`, `tcpm_register_plug_altmodes()`.

Dependencies:
- Heavy use of Linux Type-C/PD core (`linux/usb/pd*.h`, `tcpm.h`, `typec_altmode.h`, `usb_role_switch`, `power_supply`).
- Requires a lower-level TCPC driver exposing mandatory callbacks like `get_vbus`, `set_cc`, `get_cc`, `set_polarity`, `set_vconn`, `set_vbus`, `set_pd_rx`, `set_roles`, `pd_transmit`.
- Optional hardware features are probed via callback presence: auto VBUS discharge, FRS, SOP’ cable comms, current limit, orientation, VBUS-vSafe0V detection, contaminant checks.

Integration role:
- This is the reusable mid-layer between hardware-specific TCPC drivers and the kernel Type-C/PD framework.
- Hardware drivers mostly translate register/interrupt activity into `tcpm_*` events and implement `tcpc_dev`; TCPM handles policy, timing, retries, role changes, PD contracts, and exported user/kernel interfaces.
- It also exposes a `power_supply` for source characteristics and lets higher layers switch PD profiles through `pd_set` and PPS/AVS controls.

Risks:
- High state complexity: several interacting state machines (`state`, `ams`, `vdm_state`) plus delayed timers; regressions are likely around racey transitions and uncommon swap/reset paths.
- Locking is nontrivial. `tcpm_handle_vdm_request()` deliberately drops `port->lock` around altmode callbacks to avoid AB/BA deadlocks; changes here are sensitive.
- Many spec-compatibility workarounds exist for broken partners (revision downgrade, extra `GET_SOURCE_CAP`, soft-reset fallbacks, SOP’ discovery weaving). Behavior can be interoperability-driven rather than purely spec-minimal.
- Capability parsing/selection is strict; bad PDO ordering or PDP values are rejected early, and sink/source re-selection can trigger renegotiation from user-visible PD profile changes.
- SOP’/cable handling is conditional on VCONN source state and negotiated revision, so cable discovery bugs can hide behind state-dependent gating.

Study notes:
- Best reading path: `tcpm_register_port()` -> `tcpm_init()` -> `tcpm_state_machine_work()`/`run_state_machine()`.
- For PD RX/TX flow: `tcpm_pd_receive()` -> `tcpm_pd_rx_handler()` -> `tcpm_pd_*_request()`, and `tcpm_pd_transmit()`/`tcpm_pd_transmit_complete()`.
- For negotiation logic, focus on `tcpm_pd_build_request()`, `tcpm_pd_select_pdo()`, `tcpm_pd_build_pps_request()`, `tcpm_pd_build_spr_avs_request()`.
- For alt modes, track `tcpm_send_discover_work()`, `tcpm_pd_svdm()`, `svdm_consume_*()`, and the `typec_altmode_ops` callbacks.
