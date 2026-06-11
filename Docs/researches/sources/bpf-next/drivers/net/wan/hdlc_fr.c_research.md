# Research: sources/bpf-next/drivers/net/wan/hdlc_fr.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_fr.c`
- Purpose: Frame Relay protocol support, including PVC management, LMI processing for ANSI/CCITT/Cisco modes, and optional bridged Ethernet PVCs.
- Important symbols/config: `struct frad_state` stores FR/LMI settings and global link state; `struct pvc_device` represents a DLCI with `main` and/or `ether` child netdevices; `fr_lmi_send()/fr_lmi_recv()` implement DCE/DTE LMI state machines; `fr_add_pvc()/fr_del_pvc()` dynamically create/remove `pvc%d` and `pvceth%d`.
- Dependencies: generic HDLC core, Ethernet helpers, netdevice registration, timers, and Frame Relay constants from `<linux/hdlc.h>`.
- Integration role: the main FRAD device attaches to generic HDLC, then fans traffic out to per-PVC child interfaces based on DLCI and SNAP/NLPID parsing.
- Risks/study notes: a lot of behavior depends on `settings.dce` and `settings.lmi`; reading the header comment is important because `exist/new/active` semantics are subtle. PVC state updates are distributed across LMI receive, LMI send, and open/close paths. Child device lifetime and `dce_pvc_count` must stay synchronized.
