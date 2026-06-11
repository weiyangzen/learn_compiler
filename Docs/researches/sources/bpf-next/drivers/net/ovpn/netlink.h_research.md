# Research: sources/bpf-next/drivers/net/ovpn/netlink.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/netlink.h`
**Purpose:** small public header for module-wide netlink lifecycle and notification entry points. **Important symbols/config:** `ovpn_nl_register()`, `ovpn_nl_unregister()`, plus peer delete/float and key-swap notify helpers. **Dependencies/integration:** consumed by peer/socket/main-side code that needs to signal userspace. **Risks/study notes:** intentionally narrow API; all policy/schema details stay private to `netlink.c`.
