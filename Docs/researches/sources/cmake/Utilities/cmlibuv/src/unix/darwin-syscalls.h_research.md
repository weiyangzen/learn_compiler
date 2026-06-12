# Research: sources/cmake/Utilities/cmlibuv/src/unix/darwin-syscalls.h

## Purpose
This header declares Darwin-specific socket syscalls and the `mmsghdr` structure variant needed by libuv when batching message send/receive operations on macOS.

## Important APIs/Data Structures
- `struct mmsghdr` wraps a `struct msghdr` plus `msg_len`.
- Function declarations: `recvmsg_x()` and `sendmsg_x()`.
- The header references Apple’s `socket.h` layout contract in a comment.

## Control Flow
- No executable logic is present. The header supplies type and prototype information for callers that may invoke these syscalls directly.

## Dependencies
- `<sys/types.h>` and `<sys/socket.h>`.
- Darwin kernel/libc support for `recvmsg_x` and `sendmsg_x`.

## Integration Points
- Networking code on Darwin can include this header when it wants batched send/receive syscalls not exposed through more portable headers.
- It complements the broader Darwin backend rather than standing alone.

## Risks
- ABI drift between this local `mmsghdr` declaration and Apple’s actual syscall expectations would be serious.
- The syscalls are Darwin-specific, so callers must guard usage carefully in cross-platform code.

## Test/Build Signals
- The file is intentionally tiny and platform-targeted.
- Its presence signals that some Darwin networking paths may want Linux-like batched message capabilities via Apple-specific entry points.
