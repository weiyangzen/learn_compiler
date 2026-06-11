# Research: sources/bpf-next/drivers/soundwire/debugfs.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/debugfs.c`
Purpose: SoundWire debugfs support for bus/slave register dumps and a userspace-triggered arbitrary read/write/BPT command interface. Important symbols: `sdw_bus_debugfs_init()`, `sdw_slave_debugfs_init()`, `sdw_slave_reg_show()`, debugfs state setters (`set_command`, `set_command_type`, `set_start_address`, `set_num_bytes`), `cmd_go()`, and `do_bpt_sequence()`. Dependencies: debugfs, firmware loading, runtime PM, core I/O helpers (`sdw_nread_no_pm`, `sdw_nwrite_no_pm`, `sdw_bpt_send_sync`), and global module state for command parameters.

Integration role: attaches per-master and per-slave debug trees under `/sys/kernel/debug/soundwire`, enabling direct inspection and raw transactions outside normal codec-driver flows. Risks: command control uses file-global mutable state (`cmd`, `start_addr`, `num_bytes`, `firmware_file`, `read_buffer`), so concurrent use across slaves is unsafe and intentionally taints the kernel; arbitrary register/BPT access can perturb hardware state behind the driver’s back. Study notes: `command_type=1` switches from normal column-0 transfers to BRA/BPT transactions; writes can source payload from a firmware file.
