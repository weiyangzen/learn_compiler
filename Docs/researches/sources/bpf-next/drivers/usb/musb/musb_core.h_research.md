# Research: sources/bpf-next/drivers/usb/musb/musb_core.h

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_core.h`
- Purpose: Core public definitions for MUSB driver internals: platform ops, controller/endpoint structs, state helpers, and inline wrappers.
- Important symbols:
  - `struct musb_platform_ops` defines the glue contract.
  - `struct musb_hw_ep`, `struct musb`, context structs, quirk bits.
  - State/mode macros: `MUSB_HST_MODE`, `MUSB_DEV_MODE`, `is_host_active`, `is_peripheral_active`.
  - Inline platform dispatchers and OTG-state helpers.
- Dependencies/integration:
  - Pulls together debug, DMA, I/O, gadget, host, and register headers.
  - Heavily used across core, glue, DMA, and debug files.
- Risks:
  - `struct musb` is large and cross-cutting; many subsystems mutate shared fields under spinlock assumptions.
  - Quirk-bit contract is expansive and loosely typed.
- Study notes:
  - Good file for architecture reading: it shows all major state, queues, PM fields, and extension hooks in one place.
