# Research: sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.py`
- Purpose: controller for mesh VXLAN/GRETAP mode, optionally with DHCP-based bridge addressing.
- Key symbols/config: parses `num_hosts`, `host_id`, `dhcp`, `gretap`; populates `tunkey2if`/`if2tunkey` for each remote host and VNI; optionally spawns `dnsmasq` and `dhclient`.
- Integration/risk/study notes: operationally dense and very side-effectful; DHCP address acquisition uses a busy retry loop reading `ip addr show`, and process/file cleanup is best effort.
