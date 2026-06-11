# Research: sources/bpf-next/drivers/cxl/core/port.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/port.c`
- Purpose: central CXL topology manager for `cxl_port`, `cxl_dport`, and decoder objects, plus the `cxl` bus registration and rescan/workqueue plumbing.
- Important symbols/configuration: `cxl_port_ida` and `cxl_root_buses` allocate global IDs / non-PCI root-bus mappings; `cxl_port_type`, `cxl_decoder_*_type`, and `cxl_bus_type` define device model identity; sysfs attribute groups expose decoder geometry, region hooks, DPA controls, and port status.
- Key flows: `devm_cxl_add_port()` / `devm_cxl_add_root()` create ports; `devm_cxl_add_dport()` and `devm_cxl_add_rch_dport()` add downstream ports; `devm_cxl_enumerate_ports()` walks ancestor topology for memdevs and builds missing intermediate ports; `cxl_*_decoder_alloc()` plus `cxl_decoder_add()` register decoders.
- Dependencies: Linux device core, xarray/ida, sysfs/debugfs, PCI helpers, CXL register setup from `regs.c`, region interfaces from `region.c`, and RAS helpers via `devm_cxl_dport_ras_setup()`.
- Integration role: this file is the glue between firmware/PCI-discovered topology and higher-level region / memdev drivers; it also computes path performance with `cxl_endpoint_get_perf_coordinates()`.
- Risks: heavy lifetime coupling to devres action ordering (`delete_switch_port()`, endpoint autoremove paths); multiple lock domains (`cxl_rwsem.region`, `cxl_rwsem.dpa`, per-device locks) make detach / re-enumeration race-prone; RCH and VH paths diverge in subtle ways; many sysfs writes mutate live decode state.
- Study notes: follow `devm_cxl_enumerate_ports()` for dynamic topology assembly, `cxl_port_attach_ep`/detach logic for endpoint lifetime, and `cxl_decoder_add_locked()` for the decoder registration boundary.
