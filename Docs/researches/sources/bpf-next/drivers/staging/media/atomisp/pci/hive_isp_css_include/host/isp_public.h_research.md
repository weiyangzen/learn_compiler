# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isp_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isp_public.h`
Host-facing ISP cell control surface: IRQ enable, status/control register access with bit helpers, DMEM block access, 32-bit DMEM helpers, a word-concatenation utility, and lifecycle/status calls like `isp_start`/`isp_wake`. It depends on `system_local.h` and `type_support.h`, and is the main raw host entry into ISP execution state. Risks are obvious: direct register/DMEM programming, raw addresses, and implementation-defined meaning of ready/sleep bits.
