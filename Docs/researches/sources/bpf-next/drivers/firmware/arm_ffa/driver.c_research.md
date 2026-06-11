# Research: sources/bpf-next/drivers/firmware/arm_ffa/driver.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/driver.c`
- Purpose: main Arm FF-A core driver: negotiates firmware version, maps RX/TX buffers, discovers partitions, exposes FF-A ops, handles direct/indirect messaging, memory share/lend/reclaim, and notification/IRQ plumbing.
- Important symbols/config: global `drv_info`; version gates `FFA_DRIVER_VERSION`/`FFA_MIN_VERSION`; large exported ops table `ffa_drv_ops`; partition discovery via `ffa_partition_probe`; notification machinery via `ffa_notification_*`, notifier hash, per-CPU IRQ workqueue; init path `ffa_init`, exit path `ffa_exit`.
- Dependencies/integration: consumes `invoke_ffa_fn` from transport, registers `ffa_device`s on `ffa_bus_type`, fills `struct ffa_ops` used by client drivers, and uses ACPI/DT IRQ mapping plus CPU hotplug/percpu IRQ APIs.
- Risks: very stateful code with multiple protocol-version branches, native vs legacy opcodes, RX/TX buffer locking, fragmenting memory descriptors, and notification callback registration. Bugs here can break cross-world messaging or memory delegation semantics. The comment on `MEM_LEND` correctly notes access-safety is partly caller-enforced.
- Study notes: read in layers: initialization/feature probing first, then messaging APIs (`direct_req`, `send2`, `direct_req2`), then memory ops, then notifications/IRQ setup, then partition registration. `ffa_linux_errmap` and helper wrappers centralize firmware error translation.
