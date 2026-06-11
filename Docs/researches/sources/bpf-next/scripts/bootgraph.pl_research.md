# Research: sources/bpf-next/scripts/bootgraph.pl

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/bootgraph.pl`
- Purpose: converts `dmesg` with `printk.time=1` and `initcall_debug` into an SVG timeline of initcalls and async waits.
- Important symbols: regex-driven extraction into `%start`, `%end`, `%type`, `%pids`; optional `-header` adds `uname -a` and `date`; SVG emission uses color rotation by PID row and a duration threshold to filter short events.
- Dependencies/integration: consumes kernel boot logs from stdin and emits standalone SVG to stdout.
- Risks/study notes: parsing is heuristic and tied to specific printk formats like `calling`, `initcall ... returned`, `async_waiting`, `async_continuing`. Function names are keyed as strings, so repeated names could collide if the log format reused them unusually.
