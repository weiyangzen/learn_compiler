# Research: sources/bpf-next/tools/testing/selftests/net/openvswitch/ovs-dpctl.py

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/openvswitch/ovs-dpctl.py`
Purpose: Python control plane utility for OVS selftests, implementing datapath/vport/flow management, upcall printing, psample listening, and text<->netlink parsing for flow keys/actions. Core symbols are `OvsDatapath`, `OvsVport`, `OvsFlow`, `OvsPacket`, `PsampleEvent`, plus parser/formatter types `ovskey` and `ovsactions` that encode OVS generic-netlink ABI details, including CT, NAT, sample/psample, trunc, clone, tunnel metadata, and UFID flow messages. Dependencies are `pyroute2 >= 0.6`, generic-netlink OVS families, and kernel psample support; integration role is as the executable backend invoked throughout `openvswitch.sh`. Risks/study notes: parsers are hand-written and assume strict token layouts, so malformed strings can raise index/parse errors; several default arguments instantiate sockets/objects eagerly (`OvsPacket()`, `NDB()`), which is convenient for the CLI but couples construction to live netlink availability.
