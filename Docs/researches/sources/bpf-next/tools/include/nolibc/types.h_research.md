# Research: sources/bpf-next/tools/include/nolibc/types.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/types.h`
- Purpose: defines nolibc-visible fundamental structs/macros missing or unsuitable from host libc headers.
- Important symbols: `struct timespec`, `struct timeval`, file mode macros, `PATH_MAX`, `MAP_FAILED`, reboot aliases, wait-status macros, `struct linux_dirent64`, nolibc `struct stat`, `clockid_t`, `timer_t`, `container_of`.
- Dependencies: `std.h`, `<linux/mman.h>`, `<linux/stat.h>`, `<linux/time_types.h>`, `<linux/wait.h>`, plus the include trick around `<linux/time.h>`.
- Integration role: ABI-facing type foundation for the rest of nolibc headers.
- Risks/study notes: this file intentionally shadows libc concepts, so mixed inclusion with system libc headers can be delicate. `struct stat` is explicitly a userspace translation target, not the raw syscall layout.
