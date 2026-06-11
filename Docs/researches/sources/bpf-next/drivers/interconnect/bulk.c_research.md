# Research: sources/bpf-next/drivers/interconnect/bulk.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/bulk.c`
- Purpose: thin bulk helper layer for interconnect consumers. It batches `of_icc_get()`, `icc_put()`, bandwidth voting, and enable/disable over `struct icc_bulk_data[]`, including a devres-managed variant.
- Important symbols/configuration: `of_icc_bulk_get()` acquires named DT paths and rolls back on first failure with `icc_bulk_put(i, paths)`; `icc_bulk_set_bw()` and `icc_bulk_enable()` stop on first error; `devm_of_icc_bulk_get()` stores only the caller-owned `paths` pointer and count in `struct icc_bulk_devres`.
- Dependencies/integration: depends directly on core APIs from `interconnect-provider.h`/`core.c` (`of_icc_get`, `icc_put`, `icc_set_bw`, `icc_enable`, `icc_disable`) plus the device resource framework.
- Risks/study notes: bulk set/enable are not transactional across the whole array except `icc_bulk_enable()`’s rollback path; `icc_bulk_set_bw()` leaves earlier successful votes intact on later failure. Devres assumes the caller’s `paths` storage remains valid for device lifetime.
