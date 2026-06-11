# Research: sources/bpf-next/tools/testing/selftests/net/fq_band_pktlimit.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fq_band_pktlimit.sh`
Purpose: Standalone shell test for fq qdisc per-band packet limits using delayed transmit (`SO_TXTIME`) traffic.

Important symbols/configuration: Creates a dummy interface, assigns IPv6, installs `fq` with `limit 10`, sends 20 UDP packets twice on the default band and once on priority band 7 using `./cmsg_sender`, then reads `tc -s qdisc` “Sent” lines into `OUT1`-`OUT4`. Expected behavior is 10 queued/10 dropped on first band, then 20 more drops on same band, then an independent 10 queued/10 dropped on the other band, followed by 20 eventual sends after sleeping.

Dependencies: `ip`, `tc`, helper binaries `in_netns.sh` and `cmsg_sender`.

Integration role: Regression test for qdisc accounting and admission control, specifically that the configured packet limit applies per band rather than globally.

Risks: String-matching against `tc -s` output is brittle. Timing depends on `DELAY=400000` and `sleep 0.6` being sufficient for queued packets to release.

Study notes: The private-netns re-exec pattern is used to avoid polluting the caller namespace without implementing explicit cleanup logic.
