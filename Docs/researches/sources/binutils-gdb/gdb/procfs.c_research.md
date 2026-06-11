# Research: sources/binutils-gdb/gdb/procfs.c

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/procfs.c`
Purpose: Solaris `/proc` native target for GDB using the read/write procfs interface, covering attach/detach, run control, register and memory access, thread/LWP tracking, watchpoints, `info proc`, and core-note emission.

Important symbols/configuration: `procfs_target` implements `inf_child_target`; `procinfo` caches per-process/per-LWP state (`ctl_fd`, `status_fd`, `as_fd`, saved traced sets, cached `pstatus_t`, thread list, validity bits); path formats like `CTL_PROC_NAME_FMT`; `open_with_retry` handles `/proc` races; many helpers wrap procfs control commands (`PCSTOP`, `PCRUN`, `PCSSIG`, `PCSFAULT`, `PCWATCH`, etc.). `auxv_parse` has a 64-bit Solaris-specific parser under `PR_MODEL_NATIVE == PR_MODEL_LP64`.

Dependencies/integration: tightly coupled to GDB target/core APIs (`inferior`, `gdbthread`, `regcache`, `gdbarch`, `elf-bfd`, `auxv`) and Solaris headers (`sys/procfs.h`, `sys/fault.h`, `sys/syscall.h`). It registers CLI commands (`proc-trace-entry/exit`, `proc-untrace-entry/exit`) and target ops via `add_inf_child_target`.

Risks: code carries many single-inferior assumptions despite list-based storage; thread handling is partly opportunistic and marked by FIXMEs; cache invalidation is manual and easy to get wrong; hardware watchpoints only work when host and target pointer sizes match; many error paths destroy `procinfo` and raise immediately; syscall/stop translation logic is old and Solaris-specific.

Study notes: follow the layers in order: `procinfo` lifecycle, procfs wrappers, target ops (`attach`, `wait`, `resume`, register/memory xfers), then corefile/mapping helpers. `wait` is the key control-flow function. Thread support is LWP-based, not abstract thread API first.
