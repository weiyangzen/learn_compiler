# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-pagefault.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-pagefault.c`
Purpose: regression test for page faults during TM signal delivery, using `userfaultfd` to ensure page faults occur precisely when the kernel touches the altstack and crafted linked contexts. Important symbols: `setup_uf_mem()`, `fault_handler_thread()`, `get_uf_mem()`, and `signal_handler()` which rewrites `uc_link` and `v_regs` into userfaultfd-managed memory. Dependencies: `userfaultfd`, pthreads, altstack, TM, and signal delivery. Integration role: targets a kernel “bad thing” path where TM signal handling could crash or hang when faulting in user memory. Risks/study notes: this is a sophisticated concurrency/fault-injection test; the backing-copy mechanism exists specifically to avoid secondary userspace corruption after the page fault resolves.
