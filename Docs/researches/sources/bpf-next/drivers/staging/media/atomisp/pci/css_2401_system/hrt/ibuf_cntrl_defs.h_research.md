# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/ibuf_cntrl_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/ibuf_cntrl_defs.h`
**Purpose:** register layout and token definitions for the input-buffer controller and its interaction with DMA/stream2mmio. **Key symbols:** proc/shared register indices, command encodings, ack token bitfields, and per-proc bank sizing. **Deps/integration:** foundational for `ibuf_ctrl_global.h` and any ibuf control logic; composes with stream2mmio and DMA token formats. **Risks/study notes:** this is protocol-defining code; any mismatch with RTL breaks controller handshakes. Comments indicate hybrid “real register” and HSS-model-only definitions.
