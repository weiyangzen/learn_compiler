# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.h`
- Purpose: compact representor-specific header defining polling intervals, descriptor state, and public create/destroy/module init entry points.
- Important symbols: `LIO_VF_REP_REQ_TMO_MS`, `LIO_VF_REP_STATS_POLL_TIME_MS`, `struct lio_vf_rep_desc`, `lio_vf_rep_create/destroy`, `lio_vf_rep_modinit/modexit`.
- Dependencies: includes types declared elsewhere such as `struct octeon_device`, `struct lio_vf_rep_stats`, and `struct cavium_wk`.
- Integration role: shared contract between representor implementation and the broader driver; `struct lio_vf_rep_desc` is the netdev private area used throughout `lio_vf_rep.c`.
- Risks: header is thin but state layout matters because `netdev_priv()` consumers assume exact field presence and meaning.
- Study notes: pair this with the VF-representor request/response definitions in `liquidio_common.h`.
