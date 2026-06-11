# Research: sources/bpf-next/drivers/mmc/core/core.h

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/core.h`
- Purpose: private header for core cross-file APIs and inline helpers.
- Important symbols: `struct mmc_bus_ops`, request/power/detection prototypes, claim/release helpers, cache helpers, erase helpers, and small inlines like `mmc_claim_host()`, `mmc_pre_req()`, and `mmc_sector_mod()`.
- Dependencies: shared by most files under `drivers/mmc/core/`.
- Integration role: defines the internal contract among host, bus, block, crypto, and card code.
- Risks/study notes: many functions require the host to be claimed or retuning state to be managed correctly; those invariants are documented only implicitly by call patterns in `core.c`/`block.c`.
