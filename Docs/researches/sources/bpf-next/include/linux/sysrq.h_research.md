# Research: sources/bpf-next/include/linux/sysrq.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/sysrq.h`
- Purpose: Magic SysRq interface for registering key handlers and invoking emergency/debug actions.
- Important symbols: enable-mask bits like `SYSRQ_ENABLE_LOG`, `SYSRQ_ENABLE_BOOT`; `struct sysrq_key_op` carrying handler/help/action strings and mask; APIs `handle_sysrq()`, `register_sysrq_key()`, `sysrq_mask()`.
- Configuration/dependencies: functionality is compiled out behind `CONFIG_MAGIC_SYSRQ`; stubs return `-EINVAL` or zeroed behavior when disabled.
- Integration role: lets subsystems add or remove SysRq keys and lets low-level input/TTY code trigger handlers.
- Risks/study notes: handler enablement is split between global mask state and per-op `enable_mask`; disabled-build stubs can make registration code compile cleanly while silently disabling feature paths.
