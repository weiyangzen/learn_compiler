# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_packet.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_packet.c`
- Purpose: manual CPU extraction/injection path for frames, including IFH parsing, RX IRQ handling, TX injection, queue-watermark recovery, and manual mode setup.
- Important symbols: extraction tokens `XTR_EOF_*`, `XTR_ABORT`, `XTR_ESCAPE`; `sparx5_xtr_grp()` drains one extracted frame; `sparx5_inject()` writes IFH+payload to the injection FIFO; `sparx5_port_xmit_impl()` is the main TX path and PTP hook point.
- Dependencies: queue/status registers from `sparx5_main_regs.h`, PTP helpers (`sparx5_ptp_*`), IFH constructors from `sparx5_netdev.c`, FDMA ops from `sparx5->data->ops`, and net stack SKB helpers.
- Integration role: provides the software fallback when FDMA is unavailable and services extracted CPU traffic via `sparx5_xtr_handler()`; also arms per-port `inj_timer` from netdev registration.
- Risks: RX allocates `mtu + ETH_HLEN`, so unexpectedly large extracted frames rely on hardware sizing assumptions; EOF/status decoding depends on `STATUS_WORD_POS == 1`; lan969x and Sparx5 diverge in SKB/stat ownership after TX.
- Study notes: `sparx5_ifh_parse()` only extracts source port and a truncated timestamp; bridge-member packets are marked `offload_fwd_mark`; injection watermark stalls stop the TX queue and rely on `hrtimer` to clear hardware counters.
