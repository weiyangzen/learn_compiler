# Research: sources/bpf-next/drivers/pnp/pnpbios/bioscalls.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpbios/bioscalls.c`
Purpose: architecture-specific trampoline layer for invoking 16-bit protected-mode PnP BIOS services from 32-bit kernel code. Important symbols: the hand-written `pnp_bios_callfunc` assembly stub, `call_pnp_bios()`, per-service wrappers like `pnp_bios_get_dev_node()` and `pnp_bios_read_escd()`, and `pnpbios_calls_init()` which programs GDT descriptors for each CPU. Dependencies/integration: tightly bound to x86 segment descriptors, BIOS install-structure fields, and the higher-level `pnpbios` backend. Risks/study notes: the file openly treats some BIOSes as fatal/unsafe via `pnp_bios_is_utter_crap`; failures here are firmware/runtime integrity problems, not ordinary driver errors.
