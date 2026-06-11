# Research: sources/bpf-next/net/core/secure_seq.c

Source group: `group-004051-d8fbec717164`
Grouped report: `Docs/researches/groups/group-004051-d8fbec717164_research.md`

## `sources/bpf-next/net/core/secure_seq.c`
Purpose: generate per-flow TCP initial sequence numbers and ephemeral-port hash material using SipHash and a one-time secret.

Important symbols/configuration:
- Global secret: `static siphash_aligned_key_t net_secret`, initialized once by `net_secret_init()` via `net_get_random_once()`.
- Time component: `seq_scale()` mixes real time into TCP ISNs, approximating RFC 793-style monotonic advancement.
- IPv6: `secure_tcpv6_seq_and_ts_off()`, `secure_ipv6_port_ephemeral()`.
- IPv4: `secure_tcp_seq_and_ts_off()`, `secure_ipv4_port_ephemeral()`.
- Port shuffling cadence: `EPHEMERAL_PORT_SHUFFLE_PERIOD` (`10 * HZ`).

Dependencies/integration:
- Uses SipHash helpers, `ktime_get_real_ns()`, `jiffies`, and per-net TCP timestamp config (`net->ipv4.sysctl_tcp_timestamps`).
- Exports are consumed by TCP/port-selection code elsewhere; this file only provides hash/sequence primitives.

Risks:
- Secret is process-global in this compilation unit, not per-netns; sequence/ephemeral behavior is therefore system-wide from what is visible here.
- IPv6 TCP timestamp disabling checks `net->ipv4.sysctl_tcp_timestamps`; that cross-family field use is deliberate in code but worth verifying when tracing behavior.
- Ephemeral-port outputs depend on `jiffies / PERIOD`, so behavior changes on a coarse schedule, not per-connection randomness alone.

Study notes:
- The core distinction is `hash64` generation first, then optional timestamp-offset zeroing, then `seq_scale()` for TCP sequence values.
- IPv4 uses `siphash_3u32`/`4u32`; IPv6 hashes a packed aligned struct because addresses are 128-bit.
