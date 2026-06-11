# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-driver.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-driver.c`
- Purpose: primary PCI/V4L2 driver for Bt848/849/878/879 capture cards. It owns module parameters, device probe/remove, video/radio/VBI device registration, control handling, streaming state, IRQ dispatch, input/audio routing, TV norm selection, and crop/resource arbitration.
- Important symbols/config: `BTTV_VERSION`; global device registry `bttv_num`/`bttvs[]`; many `module_param*` tunables for buffer sizing, endian mode, GPIO/debug, crop reset, analog filtering, automute, and per-device node numbers. `bttv_tvnorms[]` defines per-standard timing/crop/VBI geometry, and `formats[]` maps V4L2 pixel formats to BT848 hardware encodings.
- Core integration points: uses `bttvp.h` internals, V4L2/vb2 APIs, board tables `bttv_tvcards[]`, subdevice calls via `bttv_call_all`, RISC/DMA helpers from `bttv-risc.c`, VBI helpers from `bttv-vbi.c`, GPIO/I2C/input setup from sibling files, and async DVB autoload through `request_module("dvb-bt8xx")`.
- Dataflow: userspace configures format/input/std/crop through `bttv_ioctl_ops`; `buf_prepare` builds per-buffer RISC programs; `start_streaming` claims `RESOURCE_*`; IRQ path advances active buffers with `bttv_irq_switch_video`/`_vbi`; `bttv_probe` initializes MMIO, IRQs, controls, card-specific hooks, I2C, tuner, radio, video nodes, and IR.
- Risks: heavy cross-coupling between crop/VBI/video resource tracking (`check_alloc_btres_lock`, `free_btres_lock`), interrupt-time list/DMA mutation under `s_lock`, many board-specific conditionals, and legacy compatibility behavior that intentionally preserves odd semantics. `set_pll`/timing tables and input switching are hardware-sensitive; wrong ordering can break sync or DMA.
- Study notes: follow `set_input` -> `video_mux`/`audio_input`/`set_tvnorm`; then `bttv_buffer_risc` in `bttv-risc.c`; then IRQ wakeup paths. The custom V4L2 private controls are direct register shims for analog decoder behavior.
