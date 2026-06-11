# Research: sources/bpf-next/tools/net/ynl/generated/Makefile

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/ynl/generated/Makefile`
Generator/build rules for per-spec YNL C artifacts and documentation. Important config: `TOOL=../pyynl/ynl_gen_c.py`, `TOOL_RST=../pyynl/ynl_gen_rst.py`, spec discovery from `Documentation/netlink/specs`, unsupported spec exclusion (`conntrack nftables`), and per-spec override `YNL_GEN_ARG_ethtool`. Integration role: transforms YAML schemas into user headers/sources/objects/docs and installable assets. Risks: generation set changes automatically with spec directory contents, and the install target copies all generated/public specs without finer dependency tracking.
