# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.c`
- Purpose: auxiliary-driver implementation for the ISYS block: device registration, async sensor binding, IRQ dispatch, runtime PM, firmware response handling, and IWAKE/LTR/DID policy.
- Key symbols/config: `isys_stream_init()` prepares the fixed stream pool; `isys_register_devices()` wires media device, video nodes, CSI-2 subdevices, and notifier; `isys_isr()` multiplexes CSI IRQs and firmware SW IRQs; `update_watermark_setting()` computes GDA/IWAKE thresholds and fabric LTR/DID programming from active stream data rates.
- Dependencies/integration/risks: integrates with PCI-level bus device glue, MMU, buttress/TSC, firmware ABI, V4L2 async sensor discovery, and CSI-2 receiver code; `isys_iwake_watermark_cleanup()` calls `list_del()` on the list head itself, which is notable and worth checking against intended list lifetime; firmware-message buffer pools are manually managed and reused between free/in-flight lists, so ownership bugs would directly affect capture command flow.
