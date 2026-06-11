# Research: sources/bpf-next/fs/signalfd.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/signalfd.c`
- Purpose: implements `signalfd`/`signalfd4`, exposing queued signals as readable records on an anonymous inode file descriptor.
- Important symbols/configuration: `struct signalfd_ctx` stores the monitored mask; `signalfd_poll()` checks thread and shared pending queues under `siglock`; `signalfd_dequeue()` blocks or returns `-EAGAIN` depending on nonblocking mode; `signalfd_copyinfo()` translates `kernel_siginfo_t` into fixed-size `struct signalfd_siginfo`; `do_signalfd4()` creates or reconfigures an fd and strips `SIGKILL`/`SIGSTOP` from the mask.
- Dependencies: signal core helpers (`dequeue_signal`, `next_signal`, `siginfo_layout`), anon-inode support, poll/read_iter VFS hooks, compat syscall wrappers, and proc fdinfo support.
- Integration role: bridges task signal delivery with file-descriptor based event loops. It lets `poll`/`select`/`epoll` consume signals without traditional handlers.
- Risks: semantics are strictly “current task’s sighand”; mask updates on an existing fd mutate shared context in place; `signalfd_poll()` assumes `current->sighand` and current task context; synchronous-only siginfo layouts are still serialized if injected asynchronously.
- Study notes: reads return whole 128-byte records only; after the first dequeued signal in a multi-record read, the code forces nonblocking behavior for subsequent dequeues in the same call.
