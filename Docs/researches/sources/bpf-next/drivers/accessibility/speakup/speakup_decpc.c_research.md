# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_decpc.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_decpc.c`
- Purpose: driver for DECtalk PC internal hardware using a bespoke DMA/command protocol, not normal tty I/O.
- Important symbols/config: large command/status constant block; `synth_dec_pc`; low-level helpers `dt_getstatus`, `dt_sendcmd`, `dt_waitbit`, `dt_wait_dma`, `dt_ctrl`, `dt_sendchar`, `testkernel`; custom `synth_flush` and `do_catch_up`.
- Dependencies: direct I/O port access, region reservation, `spk_serial_io_ops` only as shared metadata, shared synth buffer/var code.
- Integration role: deepest hardware-specific driver in this subset, translating Speakup’s character stream into DECtalk PC command/DMA transactions.
- Risks: complex state machine around `dma_state`, `STAT_*`, and `is_flushing`; probing depends on “kernel code loaded” status and fixed port candidates; many micro-delays and polling loops can fail silently under emulation or hardware variance.
- Study notes: unlike external DECtalk, this driver does its own transport protocol and does not use tty line discipline despite reusing DEC-style speech command strings.
