# Research: sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd.h

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd.h`
Public internal header for the CTU CAN FD driver family. `struct ctucan_priv` carries CAN mid-layer state, endian-aware register accessors, TX buffer queue state, NAPI, PM/device handles, and a `peers_on_pdev` list hook used by the PCI multi-core wrapper. Exported entry points are `ctucan_probe_common()`, `ctucan_suspend()`, and `ctucan_resume()`, making this the interface contract between `ctucanfd_base.c` and bus-specific frontends. Study note: `txb_head`/`txb_tail`/`txb_prio` are the core software model for hardware TXT-buffer scheduling.
