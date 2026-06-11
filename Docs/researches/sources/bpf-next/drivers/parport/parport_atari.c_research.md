# Research: sources/bpf-next/drivers/parport/parport_atari.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/parport_atari.c`
- Purpose: low-level parport backend for the Atari built-in parallel port.
- Important symbols/config:
  `parport_atari_ops` exposes Atari YM/MFP register operations and reuses generic IEEE 1284 helpers.
  `parport_atari_read/write_data()` and control accessors use the sound chip registers under local IRQ disable.
  `parport_atari_read_status()` only provides BUSY plus constant SELECT/ERROR semantics.
  `parport_atari_init()` performs one-shot built-in-port setup, registers the port, and requests the busy IRQ.
- Dependencies:
  Atari hardware headers, IRQ subsystem, parport core, generic IEEE 1284 ops.
- Integration role: another architecture-specific low-level provider beneath the common parport stack.
- Risks:
  data path is output-only in practice; `data_reverse()` is empty;
  status/control modeling is sparse, so advanced IEEE 1284 modes may be only partially meaningful.
- Study notes:
  unlike the Amiga driver, this one is simple `module_init/module_exit` rather than platform-device based;
  interrupt polarity and port direction are programmed directly through Atari-specific MFP/YM registers.
