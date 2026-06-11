# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/os.h

Source group: `group-001743-b75fe6a57501`
Grouped report: `Docs/researches/groups/group-001743-b75fe6a57501_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/os.h`
Purpose: tiny shared header defining FECS microcode error codes `E_BAD_COMMAND`, `E_CMD_OVERFLOW`, and `E_BAD_FWMTHD`. Integration: `gf100.c` includes it and decodes `E_BAD_FWMTHD` in `gf100_gr_ctxctl_isr()` when internal microcode reports a bad firmware method. Study note/risk: this is effectively the host/ucode error ABI, so numeric stability matters more than size.
