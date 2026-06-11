# Research: sources/bpf-next/drivers/tty/hvc/hvc_dcc.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_dcc.c`
- Purpose: HVC backend for ARM DCC debug console, including earlycon support.
- Important symbols/configuration: DCC status bits `DCC_STATUS_RX`/`DCC_STATUS_TX`, FIFO sizes `DCC_INBUF_SIZE`/`DCC_OUTBUF_SIZE`, optional SMP serialization path behind `CONFIG_HVC_DCC_SERIALIZE_SMP`, work items `dcc_pwork` and `dcc_gwork`.
- Dependencies: uses low-level `__dcc_*` accessors, `kfifo`, workqueues, CPU topology helpers, and HVC core entry points `hvc_instantiate()`/`hvc_alloc()`.
- Integration role: registers early boot console via `EARLYCON_DECLARE`, exposes `hvc_dcc_get_put_ops`, instantiates console slot 0, and allocates an HVC tty device at `device_initcall` time if DCC is usable.
- Risks and study notes: SMP mode deliberately funnels traffic through CPU0 and disables CPU hotplug; read/write can degrade to FIFO buffering and scheduled work instead of direct DCC access; `hvc_dcc_check()` is heuristic and time-based.
