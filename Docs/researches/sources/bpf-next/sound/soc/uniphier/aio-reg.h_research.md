# Research: sources/bpf-next/sound/soc/uniphier/aio-reg.h

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-reg.h`
- Purpose: register/bitfield header for UniPhier AIO MMIO programming, covering virtual map selectors, ports, SRC, DMA/ring-buffer blocks, interrupt registers, and SPDIF framing helpers.
- Important symbols: `A2*MAPCTR*` macros define virtual-to-real selector registers; `IPORTMX*`/`OPORTMX*` cover port format/clocking; `PBINMX*`/`PBOUTMX*` define memory formats; `CDA2D_*` define DMA channel and ring-buffer registers; `SBF_()` helps build IEC61937 repetition fields.
- Dependencies/integration: paired with `aio.h` abstractions and used by hidden implementation files to translate selector tables into MMIO writes. It also embeds constants derived from IEC61937 enums/frame lengths from `aio.h`.
- Risks: several masks/shifts are subtle and packed; misuse can silently misroute audio or misprogram clocking. There is no type safety around selector indexes or register space choice.
- Study notes: this file is the hardware contract. The comments split blocks by functional unit and are useful for mapping `uniphier_aio_swmap` selectors to actual address ranges.
