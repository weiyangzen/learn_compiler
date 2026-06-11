# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman_priv.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_priv.h`
- Purpose: internal shared declarations for the DPAA1 BMan implementation.
- Important symbols: revision constants `BMAN_REV10/20/21`; `struct bm_portal_config`; portal IRQ source bits `BM_PIRQ_RCRI`; declarations for portal creation, IRQ source enablement, cleanup helpers, and pool shutdown.
- Dependencies/integration: included by core BMan sources and tests; pulls in `dpaa_sys.h` and the public `<soc/fsl/bman.h>`.
- Risks: internal API assumes callers understand affine-portal lifetime and CPU-online caveats.
- Study notes: comments clarify that some APIs may be used before the affine CPU is online.
