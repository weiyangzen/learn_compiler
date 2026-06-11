# Research: sources/bpf-next/include/linux/usb/tcpm.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/tcpm.h`
- Purpose: Type-C Port Manager interface defining CC states, transmit enums, TCPC callback contract, and event injection APIs into the policy engine.
- Important symbols: `enum typec_cc_status`, `enum typec_cc_polarity`, PD transmit status/type enums, mux-state flags, `struct tcpc_dev`, and lifecycle/event functions like `tcpm_register_port()`, `tcpm_vbus_change()`, `tcpm_pd_receive()`.
- Dependencies/integration: higher-level policy layer atop TCPCI or custom TCPC drivers; depends on Type-C core and `pd.h`.
- Risks/study notes: callback surface is large and stateful, covering CC, VBUS, VCONN, roles, toggling, PD TX/RX, FRS, and contaminant handling; partial implementations must return sensible errors and honor timing/role expectations.
