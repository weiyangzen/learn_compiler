# Research: sources/bcc/tools/old/memleak.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/memleak.py`
Purpose: outstanding-allocation/leak detector for either `malloc/free` in a process or `kmalloc/kfree` in kernel space. Important symbols: Python helpers `decode_stack()`, `run_command_get_pid()`, BPF maps `sizes`, `allocs`, manual x86_64 frame walker `get_frame()/grab_stack()`, and periodic `print_outstanding()`. Dependencies/integration: switches between uprobes on libc and kprobes on kernel allocators; code-generation substitutes stack depth, size filters, sampling, and trace verbosity. Risks/study notes: manual stack walking is x86_64-specific and subtracts two frames heuristically; allocations are keyed only by returned address, so address reuse can blur long runs; command execution mode spawns a traced child directly.
