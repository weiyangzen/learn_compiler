# Research: sources/bpf-next/io_uring/net.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/net.h`
Internal networking interface and async message-header storage definition. Key symbol is `struct io_async_msghdr`, whose `clear` group is sized to support alloc-cache reuse and KASAN-friendly clearing; it also declares all network opcode prep/issue/cleanup functions. Dependencies are networking/uio types and io_uring types, plus BPF filter context for socket op population. Integration role is separating core/opdef from heavy net implementation while standardizing the async storage object many net ops cache in `req->async_data`. Risk is mainly structural: callers rely on `struct_group(clear, ...)` layout and cleanup contracts matching alloc-cache behavior. Study notes: this header explains why net ops request `async_size = sizeof(struct io_async_msghdr)` in `opdef.c`.
