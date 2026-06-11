# Research: sources/bpf-next/include/linux/usb/rzv2m_usb3drd.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/rzv2m_usb3drd.h`
- Purpose: tiny Renesas RZ/V2M USB3 dual-role helper header.
- Important symbols: `struct rzv2m_usb3drd` and `rzv2m_usb3drd_reset()`.
- Dependencies/integration: used by the RZ/V2M USB3 DRD driver to share controller state/reset wiring.
- Risks/study notes: the public struct exposes MMIO/reset members directly; reset helper compiles to a no-op when the config option is absent.
