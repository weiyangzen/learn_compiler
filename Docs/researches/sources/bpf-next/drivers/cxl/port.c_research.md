# Research: sources/bpf-next/drivers/cxl/port.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/port.c`
- CXL port driver: manages switch/root/endpoint ports on the CXL bus, sets up decoders and RAS, publishes CDAT, and links memdev endpoints into the port hierarchy.
- Important symbols: `cxl_port_probe()`, `cxl_endpoint_port_probe()`, `cxl_switch_port_probe()`, `cxl_port_add_dport()`, `devm_cxl_add_endpoint()`, CDAT bin attribute, and `discover_region()` auto-assembly hook.
- Dependencies / integration: builds on `cxl.h` topology objects plus PCI-side CDAT/RAS helpers from `cxlpci.h`. Endpoint ports are added by `mem.c`; switch dports are added through the `add_dport` callback on `struct cxl_driver`.
- Risks / study notes: first-dport setup opens a temporary devres group to rollback partial port initialization. RAS behavior differs between VH and RCH topologies. Region discovery is best-effort and silent failures only log `dev_dbg`, so topology may appear partially functional.
