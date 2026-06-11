# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac.h`
- Purpose: public software interface for DPMAC control and statistics.
- Important symbols/configuration: `enum dpmac_link_type`, `enum dpmac_eth_if`, `struct dpmac_attr`, link option/advertising bitmaps (`DPMAC_LINK_OPT_*`, `DPMAC_ADVERTISED_*`), `struct dpmac_link_state`, and the large `enum dpmac_counter_id`.
- Dependencies: only a forward declaration of `struct fsl_mc_io`; implementation details live in `dpmac.c` and `dpmac-cmd.h`.
- Integration role: this header is the stable API consumed by other DPAA2 components that need to query or drive MAC endpoints through the MC portal.
- Risks/study notes: the counter enum is part of the firmware-facing contract, so value stability matters. The header exposes a broad capability surface, but enforcement of sequencing and object state happens in callers or firmware, not here.
