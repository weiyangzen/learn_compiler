# Research: sources/bpf-next/include/linux/netpoll.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netpoll.h`
- Purpose: low-level polling/network-console style emergency networking support.
- Key symbols: `netpoll`, `netpoll_info`, setup/cleanup/send APIs, `netpoll_poll_lock/unlock()`, `netpoll_tx_running()`.
- Dependencies/integration: integrates with netdevice/NAPI paths and optional `CONFIG_NETPOLL`.
- Risks/study notes: designed for irq-disabled and crash/debug contexts; lock helpers spin on `napi->poll_owner`, so misuse can deadlock in sensitive contexts.
