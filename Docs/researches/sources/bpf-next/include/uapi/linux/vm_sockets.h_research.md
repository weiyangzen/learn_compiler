# Research: sources/bpf-next/include/uapi/linux/vm_sockets.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vm_sockets.h`
Purpose: generic AF_VSOCK userspace socket API, not transport-specific. Important symbols are socket options (`SO_VM_SOCKETS_*`), address constants (`VMADDR_CID_*`, `VMADDR_PORT_ANY`), `VMADDR_FLAG_TO_HOST`, version helpers, `struct sockaddr_vm`, `IOCTL_VM_SOCKETS_GET_LOCAL_CID`, and zerocopy cmsg identifiers. Dependencies: standard `sys/socket.h` outside kernel, plus `linux/socket.h` and `linux/types.h`; integration role is libc/userspace-visible socket ABI. Risks: 32/64-bit compatibility logic around `SO_VM_SOCKETS_CONNECT_TIMEOUT` is subtle, and `sockaddr_vm` size is intentionally tied to `struct sockaddr`.
