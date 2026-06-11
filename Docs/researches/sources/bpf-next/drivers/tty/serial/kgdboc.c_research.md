# Research: sources/bpf-next/drivers/tty/serial/kgdboc.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/kgdboc.c`
- Purpose: KGDB-over-console transport. It multiplexes the kernel debugger onto a polling-capable console TTY, with optional KDB keyboard input and optional early console support.
- Important symbols: global state `configured`, `config`, `kgdboc_io_ops`; lifecycle helpers `configure_kgdboc()`, `cleanup_kgdboc()`, `kgdboc_probe()`, `init_kgdboc()`, `exit_kgdboc()`, module param setter `param_set_kgdboc_var()`.
- Dependencies/configuration: Uses KGDB/KDB core (`kgdb_register_io_module`, `kgdb_connected`), console iteration under SRCU, platform driver/device for deferred probing, and `CONFIG_KDB_KEYBOARD` / `CONFIG_KGDB_SERIAL_CONSOLE` feature blocks. Early-console path adds `early_param("ekgdboc", ...)` and `early_param("kgdboc_earlycon", ...)`.
- Integration role: Finds a polling TTY driver via `tty_find_polling_driver()`, matches it to a registered console, then exposes `read_char`/`write_char` to KGDB. Keyboard reset after KDB exit is deferred NMI-safe via `irq_work` then normal workqueue.
- Risks: Configuration is global singleton state guarded by `config_mutex`; multi-device semantics are intentionally avoided. Behavior differs between kernel-command-line configuration and sysfs reconfiguration. Early console retention hooks console `exit()` and depends on careful boot ordering.
- Study notes: Good example of kernel debug plumbing: late probing converts `-ENODEV` to `-EPROBE_DEFER`, and earlycon support warns if still attached to a boot console after regular consoles should have taken over.
