# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.h

Source group: `group-002537-b1880802e9fd`
Grouped report: `Docs/researches/groups/group-002537-b1880802e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.h`

- Purpose: private header for the AF devlink layer. It defines reporter-op boilerplate, event-context structs, reporter bundles, and the top-level `rvu_devlink` container.
- Important symbols/config:
  - `RVU_REPORTERS(_name)` macro generates `struct devlink_health_reporter_ops` instances from the naming convention used in `rvu_devlink.c`.
  - `enum npa_af_rvu_health` / `enum nix_af_rvu_health` define reporter categories.
  - `struct rvu_npa_event_ctx` and `struct rvu_nix_event_ctx` store the last captured AF interrupt register values.
  - `struct rvu_npa_health_reporters` / `struct rvu_nix_health_reporters` bundle the reporter handles and deferred work items.
  - `struct rvu_devlink` ties together the devlink instance, owning `rvu`, shared workqueue pointer, and both reporter families.
- Dependencies:
  - Requires devlink types, workqueue types, and the core `struct rvu` declaration from the wider AF driver.
  - The macro depends on exact function names existing in `rvu_devlink.c`.
- Integration role:
  - This header is the glue contract between AF core code and the devlink implementation.
  - It also codifies the split between NPA and NIX health state while keeping a single `rvu_devlink` object attached to `struct rvu`.
- Risks:
  - The single `devlink_wq` in `struct rvu_devlink` is shared by both NPA and NIX reporter code; the C file currently treats it as separately owned.
  - `RVU_REPORTERS` is terse but brittle: a naming mismatch silently becomes a build break.
- Study notes:
  - Read this header first when tracing devlink reporter ownership; it shows the object graph clearly.
  - The header is intentionally small: almost all behavior lives in `rvu_devlink.c`, but the struct layout explains why that file’s lifetime/cleanup mistakes matter.
