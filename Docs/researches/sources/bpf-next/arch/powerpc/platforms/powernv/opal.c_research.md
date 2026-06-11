# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal.c`
- Purpose: central PowerNV OPAL runtime layer handling firmware discovery, message dispatch, console I/O, sysfs export, async poller lifecycle, machine-check/HMI integration, and many subsystem initializations.
- Important symbols/config: global `opal` base/entry/size, `opal_kobj`, `opal_node`, notifier array `opal_msg_notifier_head[]`, poller thread `kopald`, `opal_message_init()`, `opal_handle_events()`, `opal_message_notifier_register()`, `opal_put_chars()/flush`, `opal_machine_check()`, `opal_init()`, `opal_shutdown()`, `opal_error_code()`, SG helpers `opal_vmalloc_to_sg_list()/opal_free_sg_list()`.
- Dependencies: DT `/ibm,opal` scan, OPAL event IRQs, OPAL async completion layer, many OPAL submodules (`msglog`, `sysparam`, `powercap`, `psr`, `sensor_groups`, `power_control`, `secvar`, etc.), PowerPC machine-check/HMI infrastructure, sysfs/debug infrastructure.
- Integration role: this is the platform hub. It sets up the OPAL message IRQ path, background poller, exported firmware regions, power/error hooks, console plumbing, and child platform devices.
- Risks: queued OPAL messages are bounded (`OPAL_MSG_QUEUE_MAX`), so early notifiers can miss excess messages; init chains many subsystems with partial-failure tolerance, making cleanup asymmetric; machine-check recovery logic mixes firmware status, signal delivery, and hard reboot fallback.
- Study notes: message delivery replays queued messages on notifier registration; `opal_export_attrs()` exposes firmware memory regions into sysfs using DT-described address/size pairs, which is ABI-relevant and security-sensitive.
