# Research: sources/bpf-next/drivers/most/most_cdev.c

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/most/most_cdev.c`
- Purpose: character-device MOST component that exposes linked MOST channels as `/dev` nodes for userspace reads and writes.
- Important symbols/configuration: `struct comp_channel` wraps a linked MOST channel with a `cdev`, waitqueue, `kfifo` of `struct mbo *`, access mutex, single-open state, and transfer offset. The global `comp` registers component callbacks under name `"cdev"` and manages a major plus per-channel minors via `ida`.
- Data path: `comp_open()` validates access mode against `cfg->direction` and starts the MOST channel. `comp_write()` fetches TX MBOs from the core, copies user data into the buffer, and submits when full or when datatype is control/async. `comp_read()` drains RX MBOs received in `comp_rx_completion()`, returns data to userspace, and recycles the MBO once consumed. `comp_poll()` reports readiness from either local FIFO state or core buffer availability.
- Integration role: `comp_probe()` is the core-facing `probe_channel()` callback that allocates a `comp_channel`, installs a cdev, creates the userspace device node, and records the channel in `channel_list`. `comp_disconnect_channel()` tears that down and coordinates with in-flight users by nulling `c->dev`, stopping the core channel, and waking sleepers.
- Dependencies: relies on MOST core exported helpers, Linux cdev/class infrastructure, `kfifo`, waitqueues, and configfs subsystem registration via `most_register_configfs_subsys()`.
- Risks/study notes: this component allows only one opener at a time via `access_ref`. Lifetime is race-sensitive: completions, readers/writers, and disconnect all synchronize through `io_mutex`, `unlink`, and the `c->dev == NULL` sentinel. `CHRDEV_REGION_SIZE` is fixed at 50, so the component can only allocate that many minors from its reserved range.
