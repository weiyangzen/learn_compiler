# Research: sources/bpf-next/drivers/media/usb/as102/as10x_cmd_cfg.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd_cfg.c`
- Purpose: AS10x configuration/context command helpers.
- Important symbols: `as10x_cmd_get_context()`, `as10x_cmd_set_context()`, `as10x_cmd_eLNA_change_mode()`, and `as10x_context_rsp_parse()`.
- Dependencies/integration: sits on top of the generic command transport, using the context request/response layout from `as10x_cmd.h`.
- Risks: context responses are parsed differently from common commands; using `as10x_rsp_parse()` here would be wrong. Values are always handled as 32-bit context payloads in visible code.
- Study notes: `stream_ctrl` in `as102_drv.c` uses context writes for LNA configuration before power-on.
