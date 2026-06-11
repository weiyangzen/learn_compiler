# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/auxbus.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/auxbus.c`
Auxiliary-bus bridge for firmware-managed child services: it registers/unregisters clients with firmware (`pds_client_register`, `pds_client_unregister`), wraps client AdminQ requests (`pds_client_adminq_cmd`), and creates/deletes `pds_auxiliary_dev` instances for PF/VF-exposed services. It depends on PCI PF lookup, exported `pdsc_adminq_post`, Linux auxiliary bus APIs, and PF `config_lock`; integration-wise it is how `main.c` and `devlink.c` surface FWCTL/vDPA-like child functions. Risks/study notes: request payloads are truncated to `client_cmd` size with `min_t`, so oversized client commands silently clip; teardown ignores unregister failure and still removes the aux device; feature enablement is gated by both firmware-advertised `vif_types[]` and driver-maintained `viftype_status[]`.
