# Research: sources/bpf-next/drivers/hv/mshv_common.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_common.c`
Purpose: shared Hyper-V hypercall helper implementations plus x86-only sleep/poweroff support used by one or more modules.

Important symbols/configuration: batched register access uses `HV_GET_REGISTER_BATCH_SIZE` and `HV_SET_REGISTER_BATCH_SIZE` derived from hypercall input/output page size. `hv_call_get_vp_registers()` and `hv_call_set_vp_registers()` disable local IRQs, reuse per-CPU hypercall buffers, loop on rep hypercalls, and advance by `hv_repcomp(status)`. `hv_call_get_partition_property()` issues a normal hypercall and returns a single `u64`. Under `CONFIG_X86`, `hv_initialize_sleep_states()` populates `HV_SYSTEM_PROPERTY_SLEEP_STATE` from ACPI S5 data; reboot notifier registration and `hv_machine_power_off()` rely on that state.

Dependencies/integration: uses `hyperv_pcpu_input_arg`/`output_arg`, `hv_do_rep_hypercall()`, `hv_do_hypercall()`, ACPI sleep APIs, reboot notifier APIs, and Hyper-V status conversion helpers. Exports the generic register/property helpers with `EXPORT_SYMBOL_GPL`.

Risks: IRQ disabling scopes are deliberate because per-CPU hypercall pages are reused unsafely if preempted/interrupt-nested. The batched loops trust forward progress via `hv_repcomp(status)`; a malformed success status with zero completions would livelock. Sleep-state init is x86-only and depends on ACPI S5 support being available before notifier use.

Study notes: compare these generic helpers with the richer helpers in `mshv_root_hv_call.c`; the common file only covers operations useful across modules.
