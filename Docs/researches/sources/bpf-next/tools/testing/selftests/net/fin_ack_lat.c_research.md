# Research: sources/bpf-next/tools/testing/selftests/net/fin_ack_lat.c

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fin_ack_lat.c`
- Purpose: standalone latency probe for FIN/ACK race behavior using a loopback TCP client/server pair.
- Important symbols/configuration: `timediff()` converts `timeval` pairs to microseconds; `client()` loops forever creating short-lived TCP connections with `SO_LINGER {1,0}` and `TCP_NODELAY`, measures connect-send-read-close latency, and only prints when latency exceeds `100000` us; `server()` accepts, reads one integer, and closes immediately.
- Dependencies: libc networking APIs, `error()` from `<error.h>`, POSIX sockets/signals/fork.
- Integration role: binary used by the companion shell test to detect latency spikes by counting printed lines.
- Risks: signal handler likely calls `kill()` with reversed arguments (`kill(SIGTERM, child_pid)`), which makes cleanup semantics suspicious. `send()` result is unchecked. Server never writes back, so client’s `read()` is effectively waiting for EOF after close. Integer buffer is uninitialized before `send()`, though payload contents do not matter.
- Study notes: the latency threshold is intentionally coarse; normal iterations stay silent, and the shell harness treats any output line as a spike.
