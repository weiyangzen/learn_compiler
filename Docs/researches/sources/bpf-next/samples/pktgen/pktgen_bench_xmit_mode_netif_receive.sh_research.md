# Research: sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_netif_receive.sh

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_netif_receive.sh`
- Purpose: pktgen benchmark script that injects packets into the RX path using `xmit_mode netif_receive`, primarily for ingress-path measurement.
- Key symbols: sources `functions.sh` and `parameters.sh`; sets defaults like invalid `DST_MAC`, burst `1024`, and large `COUNT`; per-thread loop configures pktgen device instances and writes `xmit_mode netif_receive`.
- Dependencies/integration: uses pktgen procfs control wrappers and the shared parameter/IP parsing helpers.
- Risks/study notes: invalid destination MAC/IP are intentional to drop traffic after ingress handling; script resets pktgen state unless append mode is set and prints per-device `Result:` blocks after `pg_ctrl "start"`.
