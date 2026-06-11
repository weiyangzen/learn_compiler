# Research: sources/bpf-next/tools/power/pm-graph/bootgraph.py

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/bootgraph.py`
Python tool that captures or reprocesses boot dmesg/ftrace data into an HTML boot timeline. Key components are `SystemValues` (runtime/config container extending `sleepgraph` support code), `Data` (parsed boot actions/callgraphs), `parseKernelLog`, `parseTraceLog`, `retrieveLogs`, `createBootGraph`, plus reboot/cron/grub helpers for automated capture. Dependencies are heavy on the unseen `sleepgraph.py` module (`aslib`), Linux boot logs, ftrace, cron, and grub tooling. Integration role is a specialized pm-graph frontend for boot-time analysis up to userspace init start. Risks: powerful reboot/grub/cron mutations are performed directly, parser logic is regex-driven and log-format-sensitive, and HTML generation is bespoke rather than templated.
