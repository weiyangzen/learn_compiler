# Research: sources/bpf-next/drivers/hv/vmbus_drv.c

Source group: `group-001877-c7db5adc84e4`
Grouped report: `Docs/researches/groups/group-001877-c7db5adc84e4_research.md`

## `sources/bpf-next/drivers/hv/vmbus_drv.c`
- Purpose: main Hyper-V VMBus bus driver, handling bus registration, device/driver matching, channel/message interrupt dispatch, sysfs exposure, ACPI/OF resource discovery, MMIO pool management, suspend/hibernate integration, and module lifecycle.
- Important symbols/config:
  - Core globals: `vmbus_root_device`, `vmbus_irq`, `vmbus_interrupt`, `is_confidential`, `hyperv_mmio`, `fb_mmio`, `hyperv_cpuhp_online`.
  - Bus object: `hv_bus` with match/probe/remove/shutdown/PM/sysfs hooks.
  - Driver extensibility: dynamic IDs via `struct vmbus_dynid`, `new_id`/`remove_id` sysfs handlers, and `hv_vmbus_get_id()`.
  - Interrupt path: `vmbus_isr()` -> `__vmbus_isr()` -> `vmbus_chan_sched()` plus `vmbus_message_sched()`. Under `CONFIG_PREEMPT_RT`, work is deferred to per-CPU `vmbus_irq/%u` threads.
  - Message path: `__vmbus_on_msg_dpc()` copies Hyper-V messages into private memory, validates type/length, and either invokes handlers directly or queues work based on `channel_message_table`.
  - Sysfs coverage is extensive: bus-level, device-level, and per-channel attributes, including optional mmap-enabled `ring` binary attribute.
- Dependencies:
  - Directly depends on the Hyper-V core and SynIC APIs: `hv_init`, `hv_synic_alloc`, `hv_synic_init`, `hv_synic_cleanup`, `vmbus_connect`, `vmbus_disconnect`, `vmbus_request_offers`, `vmbus_onmessage`, `vmbus_initiate_unload`, `hv_setup_vmbus_handler`.
  - Uses ring-buffer helpers from `ring_buffer.c` for debugging and data-path coordination.
  - Integrates with Linux bus/device model, sysfs/kobjects, ACPI, OF, IRQ APIs, workqueues, tasklets, PM/noirq, syscore ops, panic/kexec/crash notifiers, and MMIO resource management.
- Integration role:
  - It is the central coordinator for all Hyper-V channel drivers registered through `__vmbus_driver_register()`.
  - Creates child `hv_device` instances, exposes per-channel kobjects under `channels/`, and mediates channel CPU retargeting through `vmbus_channel_set_cpu()`.
  - Manages host resource windows and exports `vmbus_allocate_mmio()`/`vmbus_free_mmio()` for drivers needing guest physical MMIO ranges.
  - Exports `vmbus_isr` specifically for the `mshv_vtl` module, matching the coupling seen in `mshv_vtl_main.c`.
- Risks:
  - Multiple comments document real races around offer/rescind ordering and sysfs creation vs. probe timing; callers must tolerate missing `channels/` entries transiently.
  - Suspend/hibernate flow is intricate, especially for hv_sock and subchannels; correctness depends on workqueue draining, rescind forcing, and relid remapping.
  - MMIO allocation walks a shared global resource list under a mutex; misuse by callers can fragment or overlap scarce Hyper-V-provided address windows.
  - PREEMPT_RT behavior meaningfully changes interrupt execution model; latency and locking assumptions differ from non-RT path.
- Study notes:
  - Read this file as four subsystems: bus/device model, interrupt/message delivery, sysfs/channel observability, and platform/MMIO initialization.
  - The long comments around `vmbus_add_dynid()`, rescind handling, and suspend/resume are high-value because they define the expected concurrency contract more clearly than the code alone.
