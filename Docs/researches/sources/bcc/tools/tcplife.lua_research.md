# Research: sources/bcc/tools/tcplife.lua

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcplife.lua`
- Purpose: Lua/BCC version of TCP session lifespan tracing with bytes sent/received and connection duration.
- Important symbols: BPF maps `birth` and `whoami`; one probe on `tcp_set_state`; Lua printers decode packed `ports`, timestamps, and IPv4/IPv6 addresses.
- Dependencies/config: `bcc-lua`, `ffi`, `bit`, libc `inet_ntop`/`ntohs`; CLI supports time/timestamp/csv/wide/pid/port filters.
- Integration role: parallel implementation of the Python `tcplife` idea for the Lua frontend.
- Risks/study notes: embedded BPF contains `bpf_trace_printk("tcp_set_stat");`, which is noisy and costly if left enabled; Lua printing code references `arg.csv` instead of the script’s `arg_csv` flag, which looks like a runtime bug in timestamp+CSV paths.
