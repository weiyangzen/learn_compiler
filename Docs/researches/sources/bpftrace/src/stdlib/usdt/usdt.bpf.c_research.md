# Research: sources/bpftrace/src/stdlib/usdt/usdt.bpf.c

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/usdt/usdt.bpf.c`
Purpose: BPF stdlib helper for reading a USDT argument. Important symbols: `__usdt_arg` calling `bpf_usdt_arg`. Dependencies: `vmlinux.h`, `<bpf/usdt.bpf.h>`, explicit `__VMLINUX_H__` define to control header inclusion behavior. Integration role: provides a simple stdlib wrapper over libbpf’s USDT argument extraction helper. Risks/study notes: `ctx` is intentionally type-erased because `pt_regs` layout varies by kernel version; caller correctness depends on passing a valid USDT probe context.
