# Research: sources/bpf-next/net/hsr/hsr_slave.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/hsr_slave.h`
Declares slave-port management and provides inline accessors from a netdevice back to `struct hsr_port` under RTNL or RCU. Important pieces are `hsr_port_get_rtnl()` and `hsr_port_get_rcu()`, both gated by `hsr_port_exists()` checking the RX handler identity. Integration role is concurrency-safe lookup shared by RX paths and control paths. Risk is modest but central: correctness assumes `dev->rx_handler` uniquely identifies HSR ownership.
