# Research: sources/bcc/examples/networking/CMakeLists.txt

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/CMakeLists.txt`
- Purpose: top-level installer for networking examples and subdirectories.
- Key symbols/config: installs three data files and four executable scripts, then adds subdirs for distributed bridge, neighbor sharing, vlan learning, tunnel monitor, http_filter, and xdp.
- Integration/risk/study notes: build packaging only; notable that some visible directories like `dns_matching`, `tcp_mon_block`, and `vlan_filter` are not added here.
