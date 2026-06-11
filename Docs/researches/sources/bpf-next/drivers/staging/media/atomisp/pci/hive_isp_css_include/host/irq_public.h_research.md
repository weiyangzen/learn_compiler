# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/irq_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/irq_public.h`
Low-level IRQ controller API spanning register access, channel enable/disable, pulse mode, clear-all, active-channel iteration, software IRQ raising, and virtual super-IRQ helpers. It integrates host code with both physical IRQ blocks and a synthesized `virq` layer. Main risks are hidden concurrency/state rules and the “`strtok()`-like” channel iteration contract, which is easy to misuse in handlers.
