# Research: sources/bpf-next/drivers/xen/cpu_hotplug.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/cpu_hotplug.c`
- Purpose: reacts to Xenstore CPU availability changes and online/offline CPUs accordingly.
- Important symbols/config: `enable_hotplug_cpu()`, `disable_hotplug_cpu()`, `vcpu_online()`, Xenbus watch callback `handle_vcpu_hotplug_event()`, late init registration in `setup_vcpu_hotplug_event()`.
- Dependencies/integration: Xenbus/xenstore notifier infrastructure, architecture hooks `xen_arch_register_cpu()/unregister_cpu()`, CPU hotplug/device-offline APIs.
- Risks: behavior depends on Xenstore string values `"online"`/`"offline"`; non-initial domains log read failures; hotplug operations mix present/online/hotpluggable state carefully but still depend on arch support.
- Study notes: this is a control-plane listener, not scheduler code. The watch is registered once xenstore becomes available.
