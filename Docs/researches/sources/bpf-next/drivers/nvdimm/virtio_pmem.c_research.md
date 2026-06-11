# Research: sources/bpf-next/drivers/nvdimm/virtio_pmem.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/virtio_pmem.c`
- Purpose: virtio front-end that discovers a host-provided pmem range and registers it as a libnvdimm region with async flush support.
- Important symbols/config: `id_table`, `init_vq()`, `virtio_pmem_validate()`, `virtio_pmem_probe()/remove()/freeze()/restore()`, feature `VIRTIO_PMEM_F_SHMEM_REGION`.
- Dependencies/integration: uses `struct virtio_pmem` from the header, registers an `nvdimm_bus`, and creates an `nd_region` with flags `ND_REGION_PAGEMAP` and `ND_REGION_ASYNC`, with flush callback `async_pmem_flush`.
- Risks/study notes: shared-memory-region feature is optional and explicitly disabled if region discovery fails. `virtio_device_ready()` is called before region creation because libnvdimm may start using the region before generic virtio probe completion.
