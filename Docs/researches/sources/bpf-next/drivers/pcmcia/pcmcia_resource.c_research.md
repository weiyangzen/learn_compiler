# Research: sources/bpf-next/drivers/pcmcia/pcmcia_resource.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/pcmcia_resource.c`
Purpose: 16-bit PCMCIA resource/configuration manager handling IO/memory window allocation, CIS config-register accesses, IRQ selection, and device enable/disable sequencing. Important symbols: `pcmcia_request_io()`, `pcmcia_request_window()`, `pcmcia_request_irq()`, `pcmcia_enable_device()`, `pcmcia_disable_device()`, `pcmcia_release_configuration()`, `pcmcia_fixup_iowidth()`, `pcmcia_fixup_vpp()`, and ISA IRQ probing helpers gated by `CONFIG_PCMCIA_PROBE`. Dependencies: socket `resource_ops`, low-level `set_io_map`/`set_mem_map`/`set_socket`, CIS register access via `pcmcia_read_cis_mem()`/`pcmcia_write_cis_mem()`, and public `struct pcmcia_device` resources. Integration role: this is the execution layer that turns parsed CIS/config choices into actual socket hardware programming and resource ownership. Risks/study notes: many operations require the socket to be present and the config unlocked; IO allocation has custom sharing/window accounting separate from generic resources; IRQ selection order is exclusive ISA, shared ISA, then socket PCI IRQ fallback.
