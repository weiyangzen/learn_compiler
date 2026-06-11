# Research: sources/bpf-next/include/linux/nd.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/nd.h`
- Purpose: internal NVDIMM/libnvdimm kernel API covering device drivers, namespaces, notification, and perf PMU integration.
- Important symbols: `enum nvdimm_event`, `enum nvdimm_claim_class`, `struct nvdimm_pmu`, `struct nd_device_driver`, namespace structs (`nd_namespace_common/io/pmem`), `nvdimm_read_bytes()`, `nvdimm_write_bytes()`, driver registration helpers.
- Dependencies/integration: depends on the device model, perf (`CONFIG_PERF_EVENTS`), badblocks tracking, resources, and `linux/ndctl.h`.
- Risks/study notes: namespace I/O is callback-driven through `rw_bytes`, so correctness depends on per-namespace implementation. Claiming is modeled via `claim` and `claim_class`; cross-personality ownership conflicts are part of the design surface.
