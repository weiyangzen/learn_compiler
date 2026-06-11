# Research: sources/bpf-next/drivers/usb/typec/tcpm/maxim_contaminant.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/maxim_contaminant.c`
- **Purpose:** Maxim-specific contaminant detection helper that reduces false wakeups / bad connections by probing CC/SBU resistance and switching between dry-detection and normal toggling modes.
- **Key symbols/config:** `max_contaminant_detect_contaminant()` performs the full probe: force role state, read ADC-derived resistances on CC/SBU, inspect comparators, then classify as `NOT_DETECTED`, `DETECTED`, or `SINK`. `max_contaminant_is_contaminant()` is the external policy entry point used during CC handling.
- **Dependencies/integration:** Depends on Maxim vendor TCPCI registers from `tcpci_maxim.h`, regmap access helpers, and a `struct max_tcpci_chip` embedding generic TCPCI state.
- **Risks:** Detection thresholds are fixed (`1000 kOhm` on CC/SBU) and timing-sensitive (`msleep`, `usleep_range`). The code rewrites `TCPC_ROLE_CTRL` during probing and restoration; failures can leave altered controller state.
- **Study notes:** The module is not a generic TCPM feature; it is a vendor sidecar that augments Maxim TCPCI behavior with wet-port heuristics.
