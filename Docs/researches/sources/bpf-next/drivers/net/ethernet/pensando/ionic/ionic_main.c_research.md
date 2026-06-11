# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_main.c

Source group: `group-002611-8c6b32fd7e3e`
Grouped report: `Docs/researches/groups/group-002611-8c6b32fd7e3e_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_main.c`
- Purpose: common driver control path and module entry. It translates firmware status codes to Linux errno/strings, implements AdminQ and DevCmd posting/waiting/service routines, performs top-level identify/init/reset/port-init flows, and registers the PCI/bus-facing driver module.
- Important symbols/configuration: `ionic_error_to_errno`, `ionic_error_to_str`, `ionic_opcode_to_str`; AdminQ helpers `ionic_adminq_post`, `ionic_adminq_wait`, `ionic_adminq_service`, `ionic_notifyq_service`; DevCmd helpers `ionic_dev_cmd_wait`, `ionic_dev_cmd_clean`; top-level lifecycle calls `ionic_setup`, `ionic_identify`, `ionic_init`, `ionic_reset`, `ionic_port_identify`, `ionic_port_init`, `ionic_port_reset`; module hooks `ionic_init_module` / `ionic_cleanup_module`.
- Dependencies/integration role: this is the firmware-communication spine. `ionic_lif.c` relies on `ionic_adminq_post_wait`, while probe/reset paths rely on DevCmd helpers here. It also connects with bus registration and debugfs setup.
- Risks: timeout/retry behavior is concentrated here. `ionic_dev_cmd_wait` retries `IONIC_RC_EAGAIN` with a bounded window and special-cases firmware-down transitions; mistakes here affect every control-plane command. `ionic_notifyq_service` triggers deferred reset handling and link checks, so event decoding errors can destabilize recovery. `ionic_adminq_flush` on timeout drops queued contexts intentionally.
- Study notes: treat this file as the synchronization layer between software queues and firmware/MMIO state. It is useful to study alongside `ionic_if.h` because many helpers are thin wrappers around specific command/completion layouts.
