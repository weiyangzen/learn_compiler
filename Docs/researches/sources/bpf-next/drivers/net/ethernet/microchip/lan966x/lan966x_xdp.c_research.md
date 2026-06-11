# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_xdp.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_xdp.c`
Purpose: minimal XDP control/data-path glue for LAN966x FDMA mode. Important symbols: `lan966x_xdp_setup()` swaps per-port programs and reloads the shared FDMA page-pool only when global XDP presence changes; `lan966x_xdp_run()` maps XDP actions to internal FDMA result codes and supports `PASS`, `TX`, `REDIRECT`, `DROP/ABORTED`; `lan966x_xdp_xmit()` loops over `xdp_frame`s with best-effort transmit count semantics. Dependencies/integration: requires `lan966x->fdma`, per-port `xdp_rxq`, FDMA transmit helpers, kernel XDP helpers (`bpf_prog_run_xdp`, `xdp_do_redirect`, `xdp_rxq_info_*`). Risks/study notes: XDP enablement is all-or-nothing for FDMA buffer layout, hence the reload path; `XDP_TX` reuses a page-backed transmit helper signature that deserves close ABI review; unsupported netdev_bpf commands return `-EINVAL`.
