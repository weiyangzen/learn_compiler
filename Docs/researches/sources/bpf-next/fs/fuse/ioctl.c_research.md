# Research: sources/bpf-next/fs/fuse/ioctl.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/ioctl.c`
- Purpose: implements FUSE ioctl dispatch, including generic userspace-server retry semantics for deep-copying ioctl argument graphs, restricted ioctl decoding from `_IOC_*`, private helper ioctls for file attributes, and fs-verity special cases.
- Important symbols/config: `fuse_do_ioctl`, `fuse_send_ioctl`, `fuse_copy_ioctl_iovec{,_old}`, `fuse_verify_ioctl_iov`, `fuse_setup_measure_verity`, `fuse_setup_enable_verity`; `FUSE_IOCTL_UNRESTRICTED`, `FUSE_IOCTL_COMPAT`, `FUSE_IOCTL_RETRY`, `FUSE_IOCTL_MAX_IOV`, `FUSE_VERITY_ENABLE_ARG_MAX_PAGES`; `CONFIG_COMPAT` and `CONFIG_X86_X32_ABI` affect ABI handling.
- Dependencies/integration: relies on `fuse_simple_request`, folio-backed page transport (`fuse_folios_alloc`, `copy_folio_{from,to}_iter`), usercopy helpers, fs-verity ioctls, and fileattr helpers. `fuse_ioctl_common` gates access with `fuse_allow_current_process` and `fuse_is_bad`; `fuse_file{,_compat}_ioctl` are VFS entrypoints.
- Risks: ioctl ABI translation is delicate; 32/64-bit iovec decoding and retry iov validation are explicit corruption boundaries. Restricted mode forbids server-driven retry; unexpected `FUSE_IOCTL_RETRY` there is treated as `-EIO`. Large or malformed iov lengths are capped by `fc->max_pages`.
- Study notes: the core design is “server asks for another pass with exact iovecs”; `outarg.result` is the server-returned ioctl result, while syscall transport failures return separately.
