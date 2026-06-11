# Research: sources/bpf-next/drivers/fpga/dfl-fme-br.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-br.c`
- Purpose: FPGA bridge adapter for DFL FME ports, translating bridge enable/disable requests into DFL port operations.
- Important symbols: `struct fme_br_priv` caches platform data, optional resolved `port_fdata`, and borrowed `port_ops`; `fme_bridge_enable_set()` lazy-resolves the target port then calls `ops->enable_set`.
- Dependencies/integration: depends on container-device port lookup (`dfl_fpga_cdev_find_port_data`) and the AFU-registered `dfl_fpga_port_ops`; registers bridge `"DFL FPGA FME Bridge"`.
- Risks/study notes: lookup is deferred until first bridge use; if the target port or its ops are absent, bridge enable fails at runtime rather than probe time.
