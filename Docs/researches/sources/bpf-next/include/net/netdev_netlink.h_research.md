# Research: sources/bpf-next/include/net/netdev_netlink.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netdev_netlink.h`
Purpose: tiny container for netdev-netlink binding state. Key symbol is `struct netdev_nl_sock` with a mutex and binding list. Integration role is internal bookkeeping for netdev netlink sockets. Study note: no APIs here, just shared structure layout.
