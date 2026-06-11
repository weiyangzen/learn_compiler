# Research: sources/bpf-next/drivers/comedi/comedi_pcmcia.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/comedi_pcmcia.c`
- Purpose: small COMEDI/PCMCIA glue layer that translates `comedi_device->hw_dev` into `struct pcmcia_device`, handles standard enable/disable flow, and wraps COMEDI auto-config/unconfig for PCMCIA probe/remove paths.
- Key symbols: `comedi_to_pcmcia_dev()`, `comedi_pcmcia_enable()`, `comedi_pcmcia_disable()`, `comedi_pcmcia_auto_config()`, `comedi_pcmcia_driver_register()`. Default config validation is `comedi_pcmcia_conf_check()`, which rejects `config_index == 0` and otherwise calls `pcmcia_request_io()`.
- Dependencies: COMEDI core (`comedi_auto_config()`, `comedi_driver_register()`), PCMCIA core (`pcmcia_loop_config()`, `pcmcia_enable_device()`, `pcmcia_register_driver()`), and `dev->hw_dev` having been set to the embedded `struct device` inside a `pcmcia_device`.
- Integration role: low-level PCMCIA COMEDI drivers set `config_flags`, call `comedi_pcmcia_enable()` during attach, and use the register/unregister helpers in module init/exit.
- Risks: wrong `hw_dev` type silently breaks `to_pcmcia_dev()` assumptions; callers must call `comedi_pcmcia_disable()` on failures after resource requests; callback semantics for `conf_check` are strict.
