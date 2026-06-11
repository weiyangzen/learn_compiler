# Research: sources/bpf-next/drivers/media/pci/smipcie/smipcie-ir.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie-ir.c`
- Purpose: infrared receiver support for SMI PCIe boards using rc-core raw IR events.
- Important symbols/configuration:
  - Sampling constants: `SMI_SAMPLE_PERIOD=83` and derived idle threshold `SMI_SAMPLE_IDLEMIN`.
  - IRQ control helpers: `smi_ir_enableInterrupt()`, `...disable...`, `...clear...`, `smi_ir_stop()`.
  - `smi_raw_process()` decodes packed duration samples into `ir_raw_event`s.
  - `smi_ir_decode()` reads device IR FIFO/registers, pushes raw events, and synthesizes a trailing idle event on `rbIRhighidle`.
  - `smi_ir_init()` allocates/registers `rc_dev`; `smi_ir_exit()` unregisters and tears down.
- Dependencies:
  - `rc-core`, device register macros from `smipcie.h`, and main driver IRQ path.
- Integration role:
  - Called from `smi_irq_handler()` in `smipcie-main.c`; provides remote-control input alongside DVB transport.
- Risks:
  - `smi_ir_exit()` calls both `rc_unregister_device()` and `rc_free_device()`. In rc-core, unregister often frees the device; double-free risk depends on API expectations.
  - `smi_ir_decode()` assumes `ir_count` fits in `ir->irData[256]`; visible code does not bound-check.
- Study notes:
  - Check rc-core lifetime rules if auditing for bugs; this file is otherwise self-contained.
