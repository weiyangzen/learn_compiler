# Research: sources/bpf-next/net/hsr/hsr_slave.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/hsr_slave.c`
Handles enslaved-port RX interception and slave device setup/teardown. Core symbols are `hsr_handle_frame()` (RX handler), `hsr_check_dev_ok()` admission policy, `hsr_portdev_setup()`, `hsr_add_port()`, and `hsr_del_port()`. It depends on HSR core/device/forwarding/framing code and kernel bridge/netdevice APIs; integration-wise it is the glue between ordinary Ethernet netdevices and HSR’s forwarding engine. Risks include subtle SKB header rewriting (`skb_push`, reset header/len), protocol acceptance differences between HSR and PRP/SAN, and stateful cleanup ordering around promiscuity, upper-dev links, and PRP MAC restoration.
