# Research: sources/bpf-next/include/net/ncsi.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/ncsi.h`
Purpose: small external API for NCSI-managed netdevices. Important symbols are externally visible device states, `struct ncsi_dev`, and config-gated VLAN/register/start/stop/unregister APIs with stubs when disabled. Dependencies are `net_device` and kernel config; integration role is a thin control interface for NIC sideband management. Risks/study notes: most detail is intentionally hidden in internal headers; callers must handle disabled-config stubs returning `-EINVAL`, `-ENOTTY`, or `NULL`.
