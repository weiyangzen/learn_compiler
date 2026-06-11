# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_npcm.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_npcm.c`
- Purpose: Nuvoton NPCM glue for a device-oriented ChipIdea instance with optional core clock and fixed platform-data flags.
- Important symbols: `struct npcm_udc_data`, `npcm_udc_notify_event()`, `npcm_udc_probe()/remove()`.
- Dependencies/integration: creates a child via `ci_hdrc_add_device()` with `CI_HDRC_REQUIRES_ALIGNED_DMA`, `CI_HDRC_FORCE_VBUS_ACTIVE_ALWAYS`, and UTMI PHY mode.
- Risks/study notes: visible bug risk: `probe()` stores the returned child in local `plat_ci` but never assigns `ci->ci`, while `remove()` calls `ci_hdrc_remove_device(ci->ci)`. As written, removal appears to use an uninitialized child pointer.
