# Research: sources/bpf-next/drivers/net/netconsole.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netconsole.c`
- Purpose: crash-safe / IRQ-safe kernel console over UDP using netpoll, with support for boot/module-param targets and optional dynamic configfs-managed targets, including extended log format, release prefixing, userdata, and generated sysdata.
- Important symbols: `struct netconsole_target` is the core state machine with `STATE_DISABLED`, `STATE_ENABLED`, `STATE_DEACTIVATED`, per-target netpoll config, message buffer, stats, resume work, and optional configfs-backed userdata/sysdata fields; `enabled_store()` performs enable/disable transitions and console registration; `netconsole_netdev_event()` handles interface rename/unregister/join/release and deactivates/resumes targets; `send_ext_msg_udp()` chooses non-fragmented vs fragmented extended transmission with `ncfrag=<offset>/<total>` headers; `netconsole_parser_cmdline()` parses `src-port@src-ip/dev,tgt-port@tgt-ip/mac`; `init_netconsole()` initializes boot-param targets, workqueue, notifier, configfs, and console registration.
- Dependencies: netpoll, console nbcon API, configfs when `CONFIG_NETCONSOLE_DYNAMIC`, workqueues, notifier chain, IPv4/IPv6 address parsers, debug-style per-target stats with `u64_stats_sync`.
- Integration role: hooks printk/nbcon output to network targets and keeps target liveness aligned with network device lifecycle. Configfs turns it into a runtime-configurable multi-target subsystem.
- Risks: concurrency is the main complexity: `target_list_lock`, `target_cleanup_list_lock`, configfs mutexes, RTNL, and workqueue resume paths all interact; message fragmentation logic assumes extended message contains a `;` separator between header and body; cleanup paths intentionally move targets between lists to avoid sleeping under spinlock.
- Study notes: separate two axes when reading: basic vs extended console, and static-param vs dynamic-configfs targets. The deactivated-state auto-resume machinery is central to modern behavior.
