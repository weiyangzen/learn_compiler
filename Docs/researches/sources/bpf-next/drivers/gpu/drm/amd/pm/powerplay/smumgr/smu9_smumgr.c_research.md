# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.c

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.c`
Purpose: minimal SMU9/Vega-era message transport layer. It checks whether MP1 firmware is running and provides message/argument access over SOC15 registers, with a separate path for SR-IOV-style `pp_one_vf` mode.

Important symbols/configuration: `smu9_is_smc_ram_running`, `smu9_wait_for_response`, `smu9_send_msg_to_smc`, `smu9_send_msg_to_smc_with_parameter`, `smu9_get_argument`. The main distinction is register selection: VF mode uses C2PMSG 101/102/103 instead of 66/82/90.

Dependencies: SOC15 and PCIe register access macros, Vega include files, and `pp_hwmgr` flags such as `pp_one_vf`.

Integration role: this file is infrastructure, not a full table manager. It gives higher Vega power-management code the common SMU mailbox operations.

Risks: like SMU10, send helpers report bad SMU return codes via logging but still return `0`. Any caller depending on return status alone will miss firmware-side rejection. VF/non-VF register split is easy to break if platform detection changes.

Study notes: useful mainly as a protocol reference for how SMU mailbox plumbing changed from SMU7’s indirect-register interface to SOC15 message registers.
