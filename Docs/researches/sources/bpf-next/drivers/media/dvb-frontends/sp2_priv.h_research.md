# Research: sources/bpf-next/drivers/media/dvb-frontends/sp2_priv.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/sp2_priv.h`
- Purpose: private state and bit definitions shared by SP2 implementation.
- Important symbols/config: `struct sp2` stores client, adapter, CA object, cached module access type, throttled status timestamp, and callback context; macros define access types and module control register bits like `SP2_MOD_CTL_DET`, `TSIEN`, `TSOEN`, `RST`.
- Dependencies/integration: pulls in public `sp2.h` plus `dvb_frontend.h`; used only by the driver internals.
- Risks: `ci_control` remains untyped here too; there is no locking around mutable fields like `module_access_type` or `status`.
