# Research: sources/bpf-next/arch/um/os-Linux/file.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/file.c`
Purpose: host file/socket/stat/syscall wrapper layer. Important symbols: `os_stat_*`, `os_open_file()`, `os_connect_socket()`, `os_read/write/pread/pwrite_file()`, `os_pipe()`, `os_set_fd_async()`, `os_rcv_fd_msg()`, `os_sendmsg_fds()`, `os_poll()`, mmap helpers, device major/minor helpers. Dependencies: glibc/syscalls for files, UNIX sockets, poll, fallocate, eventfd, mmap/remap. Integration role: provides the host ABI used across UML for files, fd passing, temporary backing files, timers, and external time-travel communication. Risks/study notes: `os_rcv_fd_msg()` only accepts up to `MAX_RCV_FDS=2`; some wrappers return raw syscall return values and some normalize to `0/-errno`, so call sites must know each API contract.
