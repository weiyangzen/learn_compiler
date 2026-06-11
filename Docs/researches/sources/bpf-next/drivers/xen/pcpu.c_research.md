# Research: sources/bpf-next/drivers/xen/pcpu.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/pcpu.c`
Purpose: dom0 physical-CPU management interface. It mirrors Xen physical CPU state into a custom bus with per-CPU `online` sysfs knobs and reacts to Xen `VIRQ_PCPU_STATE`.

Important symbols/configuration:
- `struct pcpu` stores Xen CPU id, ACPI id, flags, and embedded `struct device`.
- `online` sysfs attribute calls `XENPF_cpu_online/offline`.
- `xen_sync_pcpus()` queries `XENPF_get_cpuinfo` for all present CPUs and creates/removes/updates `pcpu` devices.
- `xen_pcpu_subsys` provides the sysfs namespace.

Dependencies:
- Xen platform ops and VIRQ binding.
- Linux device model, custom bus registration, workqueue.
- Optional ACPI helpers expose `xen_processor_present()` and `_PDC` capability sanitization.

Integration role:
- Administrative dom0-only interface for CPU hotplug state as seen by Xen, distinct from Linux logical CPU management.

Risks:
- Sysfs `online` is hidden for CPU0 because Xen never offlines BSP.
- State synchronization is asynchronous via VIRQ-triggered work; transient mismatches are possible.
- Error during full sync tears down all registered pcpu devices.

Study notes:
- The `struct device` embedding is straightforward; the notable part is that Xen CPU identity and Linux CPU identity are not assumed identical.
- Watch `sync_pcpu()` for create/update/remove behavior.
