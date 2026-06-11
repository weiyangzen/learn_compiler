# Research: sources/bcc/examples/lua/kprobe-write.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/kprobe-write.lua`
- Purpose: minimal Lua kprobe example counting hits on `sys_write`.
- Key symbols/config: one-element array map, `bpf.kprobe('myprobe:sys_write', ...)`, atomic `xadd(map[0], 1)`, user loop prints 10 samples.
- Integration/risk/study notes: simple sanity-check sample; syscall symbol naming may differ by kernel/arch.
