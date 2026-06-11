# Research: sources/bpf-next/drivers/platform/chrome/cros_typec_altmode.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_typec_altmode.c`
- Purpose: implements ChromeOS EC-backed USB Type-C altmode handling, especially DP and Thunderbolt, bridging EC mode control with Linux Type-C altmode objects.
- Important symbols: `cros_typec_altmode_data` stores deferred VDM response state; `cros_typec_altmode_enter()/exit()` issue `EC_CMD_TYPEC_CONTROL` enter/exit requests and schedule ACK VDMs; `cros_typec_displayport_vdm()` and `cros_typec_thunderbolt_vdm()` process incoming SVDMs; `cros_typec_displayport_status_update()` completes deferred DP status ACKs.
- Dependencies/config: Chrome EC Type-C layer (`cros_ec_typec.h`), Type-C altmode core, DP/TBT helper headers, workqueue and mutex. DP/TBT registration helpers are compiled only when corresponding `CONFIG_TYPEC_*_ALTMODE` is enabled.
- Integration role: higher-level EC Type-C driver uses this to register per-port altmodes and to forward/acknowledge VDMs while coordinating mux-driven state changes.
- Risks: deferred response state (`header`, `vdo_data`, `vdo_size`) is single-slot per altmode; work item uses pointers into owned structs, so lifecycle correctness depends on devm-managed altmode lifetime; some commands are ACKed without deeper validation.
- Study notes: the key split is “EC host command changes physical mode” versus “Linux altmode core needs protocol-visible VDM ACKs,” with workqueue serialization used to emit those VDMs.
