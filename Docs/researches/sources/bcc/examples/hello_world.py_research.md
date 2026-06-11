# Research: sources/bcc/examples/hello_world.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/hello_world.py`
- Purpose: smallest Python BCC example; attaches a kprobe to `sys_clone` and prints “Hello, World!” via trace pipe.
- Key symbols/config: inline one-function BPF program passed as `text=...`; uses BCC’s `kprobe__<symbol>` naming shortcut and immediate `.trace_print()`.
- Integration/risk/study notes: kernel symbol naming varies (`__x64_sys_clone` comment notes this), so portability depends on architecture/kernel conventions.
