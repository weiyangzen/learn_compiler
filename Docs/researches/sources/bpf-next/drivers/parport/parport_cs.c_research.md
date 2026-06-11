# Research: sources/bpf-next/drivers/parport/parport_cs.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_cs.c`
- Purpose: PCMCIA front-end that configures a card via the PCMCIA core, then hands the actual low-level port handling to `parport_pc_probe_port()`. The file is explicitly tuned for Quatech/related adapters rather than being a generic PCMCIA parport implementation.
- Important symbols/config: module param `epp_mode` controls whether `FORCE_EPP_MODE` is ORed into `config_index`; `parport_info_t` stores the `pcmcia_device`, registered `struct parport *`, and a simple `ndev` flag. `parport_config_check()` forces both I/O windows to 8-bit width before `pcmcia_request_io()`.
- Dependencies/integration: depends on the PCMCIA resource/config path (`pcmcia_loop_config`, `pcmcia_enable_device`, `pcmcia_disable_device`) and on the generic PC-style backend in `parport_pc.c`. After probing, it manually adds `PARPORT_MODE_PCSPP` and optionally `PARPORT_MODE_TRISTATE|PARPORT_MODE_EPP`.
- Risks/study notes: IRQ is mandatory here (`if (!link->irq) goto failed`), so non-IRQ cards are rejected. Failure cleanup is split across `parport_config()` and `parport_detach()`, with `parport_config()` freeing `link->priv` itself on failure; that ownership is subtle and worth checking against PCMCIA probe/remove semantics.
