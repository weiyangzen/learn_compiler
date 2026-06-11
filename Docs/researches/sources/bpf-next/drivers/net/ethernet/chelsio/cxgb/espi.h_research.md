# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/espi.h

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/espi.h`
- Purpose: public ESPI interface for the cxgb driver family.
- Important symbols/configuration: `struct espi_intr_counts` defines the software-visible ESPI error/drop counters; `struct peespi` is opaque; prototypes expose create/init/destroy, interrupt control, counter retrieval, and monitor access.
- Dependencies/integration: included by the main driver and SGE code so they can treat ESPI as an attachable submodule without knowing its private layout.
- Risks/study notes: the header is intentionally thin; almost all behavior lives in `espi.c`, so this file mainly defines the stable internal ABI between submodules.
