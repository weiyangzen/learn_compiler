# Research: sources/bpf-next/samples/watchdog/watchdog-simple.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/watchdog/watchdog-simple.c`
- Purpose: tiny watchdog keepalive loop that opens `/dev/watchdog` and writes a byte every 10 seconds.
- Important symbols: only `main()`, using `open`, `write`, `sleep`, and `close`.
- Dependencies/integration: assumes a kernel watchdog device implementing the classic character-device API.
- Risks/study notes: no timeout negotiation, no magic-close handling, and it loops forever until write failure. On real systems, opening `/dev/watchdog` may arm a hardware reset path, so this is operationally significant despite trivial code.
