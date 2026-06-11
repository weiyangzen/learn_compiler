# Research: sources/bpf-next/include/uapi/linux/gsmmux.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gsmmux.h`
Purpose: UAPI for the `n_gsm` line discipline and its mux/network/DLCI configuration ioctls.
Important symbols: `GSM_FL_RESTART`, `gsm_config`, `gsm_netconfig`, `gsm_config_ext`, `gsm_dlci_config`, and ioctls `GSMIOC_GETCONF`, `GSMIOC_ENABLE_NET`, `GSMIOC_SETCONF_EXT`, `GSMIOC_SETCONF_DLCI`.
Dependencies/integration: Includes `<linux/if.h>` for `IFNAMSIZ`, plus ioctl/types headers. Intended for tty line-discipline setup and modem mux management.
Risks/study notes: Timer units are 1/100s throughout, an easy semantic pitfall. Several fields are documented as “must be zero”/reserved, suggesting forward-compat requirements for userspace.
