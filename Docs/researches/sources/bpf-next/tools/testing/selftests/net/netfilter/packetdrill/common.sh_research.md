# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/packetdrill/common.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/packetdrill/common.sh`
- Purpose: shared packetdrill/netfilter setup script that normalizes kernel networking state before tests run.
- Important symbols/configuration: loads `nf_conntrack`, enables invalid conntrack logging, flushes `ip tcp_metrics`, sets TCP buffer sysctls, congestion control to `cubic`, disables `tcp_slow_start_after_idle` and ECN, sets `tcp_notsent_lowat`, installs `pfifo` qdisc on `tun0`, and primes conntrack via `$xtables -A INPUT -m conntrack --ctstate NEW -p tcp --syn`.
- Dependencies: shell environment must provide `$xtables`; requires `modprobe`, `sysctl`, `ip`, `tc`.
- Integration role: environment bootstrap for packetdrill-based selftests, making timing and transport behavior more deterministic.
- Risks/study notes: mutates global sysctls and qdisc in the current namespace; assumes `tun0` exists; the final `$xtables` line is a hard dependency on caller-provided command selection.
