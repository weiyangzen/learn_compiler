# Research: sources/bpf-next/include/linux/kmod.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmod.h`
- Purpose: tiny module auto-loading interface for requesting userspace `modprobe` handling from kernel code.
- Important symbols/config: under `CONFIG_MODULES`, `__request_module(wait, fmt, ...)` is the core function; convenience wrappers are `request_module`, `request_module_nowait`, and `try_then_request_module`.
- Integration role: subsystems use it to lazily request providers/drivers/features by module alias or formatted name.
- Risks/study notes: return values are described as “usually useless,” which is an important semantic warning. In `!CONFIG_MODULES` builds the API returns `-ENOSYS`, so callers must not assume autoload exists.
