# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-vbi.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-vbi.c`
- Purpose: V4L2 VBI capture interface layered on top of SAA7164 VBI DMA ports.
- Important symbols/configuration:
  - `saa7164_vbi_configure()` derives VBI timing/size from the associated encoder port.
  - Buffer allocation is fixed to NTSC-like parameters: `samplesperline=1440`, `numberoflines=18`, `pitch=1440`.
  - VBI format ioctl path reports raw greyscale VBI with explicit start/count fields.
  - Streaming lifecycle mirrors encoder logic: allocate DMA and user buffers, configure port, call `saa7164_api_set_vbi_format()`, transition STOP/ACQUIRE/PAUSE/RUN.
- Dependencies:
  - Reuses encoder helper APIs for standard/input/frequency; depends on local buffer helpers and firmware transition routines.
- Integration role:
  - Creates `/dev/vbi*` nodes and shares tuner/mux state with its paired encoder port via `enc_port`.
- Risks:
  - Code is explicitly NTSC-specific in visible buffer sizing/format reporting.
  - `fops_poll()` blocks in `wait_event_interruptible()` for non-`O_NONBLOCK` callers, which is unusual for poll semantics.
  - Like encoder code, used-list checks are sometimes done without holding `dmaqueue_lock`.
- Study notes:
  - Compare `port->enc_port = &dev->ports[port->nr - 2]` with the port numbering constants in `saa7164.h`; that pairing is essential to the analog/VBI model.
