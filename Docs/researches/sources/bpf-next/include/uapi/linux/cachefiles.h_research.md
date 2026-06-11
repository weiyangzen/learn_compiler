# Research: sources/bpf-next/include/uapi/linux/cachefiles.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/cachefiles.h`
Defines the userspace daemon messaging ABI for CacheFiles/Fscache. Core pieces are `CACHEFILES_MSG_MAX_SIZE`, the opcode enum (`OPEN`, `CLOSE`, `READ`), `struct cachefiles_msg`, per-op payloads `cachefiles_open` and `cachefiles_read`, and the completion ioctl `CACHEFILES_IOC_READ_COMPLETE`. It depends on `linux/types.h` and `linux/ioctl.h`; integration is between kernel cachefiles logic and a userspace cache manager that receives variable-length messages and replies to read completions. Main risks are message framing and payload parsing: `len` includes header plus payload, `data[]` is overloaded by opcode, and key material mixes NUL-terminated and binary segments.
