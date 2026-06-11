# Research: sources/binutils-gdb/gdb/linux-record.h

Source group: `group-000324-45bd1164d3fd`
Grouped report: `Docs/researches/groups/group-000324-45bd1164d3fd_research.md`

## `sources/binutils-gdb/gdb/linux-record.h`
- **Purpose:** ABI/configuration header for Linux process record/replay support. It defines the per-architecture size/constant table and the canonical Linux syscall enum used by the recorder.
- **Important symbols/configuration:** `struct linux_record_tdep` contains all target-dependent structure sizes, ioctl/fcntl request numbers, and syscall argument register numbers (`arg1`..`arg7`). `enum gdb_syscall` is the cross-architecture canonical syscall namespace consumed by `record_linux_system_call`; it includes common syscalls plus synthetic canonical ids for socket/sysv-IPC families and newer additions like `getrandom`, `statx`, and `clock_gettime64`.
- **Dependencies:** The header assumes GDB integer/types infrastructure (`ULONGEST`, `struct regcache`) is already visible at inclusion sites; it only declares, not defines, behavior.
- **Integration role:** Arch Linux record backends must populate `linux_record_tdep` and translate native syscall numbers into `gdb_syscall`. `linux-record.c` then uses this header as its ABI map rather than hard-coding one architecture’s layouts.
- **Risks:** Correctness depends entirely on these size/constant tables matching the inferior ABI. Any wrong structure size, ioctl code, or argument register index will cause incomplete or incorrect recording. The enum is long and effectively an ABI between arch backends and recorder logic, so accidental renumbering or mismatched mappings would be high impact.
- **Study notes:** Read this header alongside `linux-record.c`: nearly every branch there keys off a `linux_record_tdep` field or a `gdb_syscall` enumerator declared here.
