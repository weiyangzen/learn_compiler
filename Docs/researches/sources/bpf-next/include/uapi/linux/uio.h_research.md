# Research: sources/bpf-next/include/uapi/linux/uio.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/uio.h`
Defines `struct iovec` for scatter/gather I/O and extra dma-buf ancillary types. `dmabuf_cmsg` and `dmabuf_token` extend the header beyond classic POSIX UIO, while `UIO_FASTIOV` and `UIO_MAXIOV` bound vector sizes. Dependencies include `<linux/compiler.h>` for `__user` and `<linux/types.h>`. Risk is mostly ABI portability: `iovec` uses `__kernel_size_t`, and the dma-buf token/cmsg pieces assume matching ancillary-message conventions elsewhere.
