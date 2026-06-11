# Research: sources/bpf-next/drivers/char/ipmi/ipmi_poweroff.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_poweroff.c`
- **Purpose:** Installs an IPMI-backed `pm_power_off` hook and chooses a platform-specific power-off sequence after discovering an SMI.
- **Important symbols/config:** Module params `ifnum_to_use` and `poweroff_powercycle`; watcher callbacks `ipmi_po_new_smi()`/`ipmi_po_smi_gone()`; preallocated `halt_smi_msg`/`halt_recv_msg` for shutdown/panic-safe messaging; poweroff strategy table `poweroff_functions[]`.
- **Dependencies:** Uses the generic IPMI user API (`ipmi_create_user`, `ipmi_request_supply_msgs`, `ipmi_poll_interface`), SMI watcher registration, `pm_power_off`, and optional proc/sysctl exposure.
- **Integration role:** A consumer of the message-handler API. On first acceptable interface it probes `GET_DEVICE_ID`, detects ATCA/CPI1/chassis behavior, then swaps in `ipmi_poweroff_function()`.
- **Risks:** Global static state means one chosen interface at a time. Detection logic is vendor/platform heuristic and depends on specific payload offsets in `halt_recv_msg`. It reuses one static message pair for all requests, so the implementation assumes serialized execution.
- **Study notes:** There are two request styles: completion-based (`ipmi_request_wait_for_response`) and polling/run-to-completion (`ipmi_request_in_rc_mode`) for late shutdown contexts. The actual powerdown logic is platform-specific command composition, not generic chassis-only behavior.
