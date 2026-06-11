# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.h

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.h`
- Purpose: conditional interface wrapper for Compaq NVRAM support.
- Important symbols/config: `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM`; stubbed inline no-op versions when the feature is disabled; real prototypes otherwise.
- Integration role: lets the core driver call NVRAM hooks unconditionally without `#ifdef` noise in call sites.
- Risks: disabled-config stubs silently suppress persistence behavior, so runtime semantics differ materially by build config.
- Study notes: this header is purely build-time plumbing; the substantive behavior is all in `cpqphp_nvram.c`.
