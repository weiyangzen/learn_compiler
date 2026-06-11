# Research: sources/bpftrace/scripts/compare_tool_elf.sh

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/compare_tool_elf.sh`
Purpose: compare emitted ELF objects for shipped tools between two builds. Important symbols/config: requires `--emit-elf`, external `objdump`, temp workspace, file hash short-circuit before `objdump -S` diff. Dependencies/integration: validates backend binary compatibility rather than IR text; depends on `sha1sum`, `diff`, `llvm-objdump`-style disassembler output. Risks/study notes: same shared `$?` problem after running both binaries; raw ELF hash can change for harmless metadata differences, so the disassembly diff is the real signal.
