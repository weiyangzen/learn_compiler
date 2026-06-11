# Research: sources/bpf-next/drivers/soc/qcom/apr.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/apr.c`
- Purpose: Qualcomm APR/GPR transport core over RPMsg, plus a custom `aprbus` for child service drivers.
- Important symbols: `struct packet_router`, `struct apr_rx_buf`, exported messaging APIs (`apr_send_pkt()`, `gpr_send_pkt()`, `gpr_alloc_port()`), `aprbus`, `apr_add_device()`, PDR integration via `of_apr_add_pd_lookups()` and `apr_pd_status()`.
- Dependencies/integration: depends on RPMsg, OF child nodes describing services, Qualcomm PDR helpers for protection-domain lifecycle, IDR for service/port lookup, and workqueue-based RX dispatch. Probe registers APR/GPR child devices dynamically from DT and PD availability.
- Risks: RX queueing is lock-protected on insertion/removal, but `apr_rxwq()` walks `rx_list` without holding the RX lock during traversal, so concurrent producer interaction deserves scrutiny. Service registration/removal is DT/PDR-driven and dynamic; client drivers must tolerate devices appearing only when the remote service domain is up.
- Study notes: APR and GPR share most router infrastructure; the main split is packet header validation and dispatch key (`dest_svc` vs `dest_port`).
