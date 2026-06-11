# Research: sources/bpf-next/include/dt-bindings/reset/nuvoton,npcm7xx-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/nuvoton,npcm7xx-reset.h`
Purpose: NPCM7xx reset bindings modeled around three register blocks: `IPSRST1`, `IPSRST2`, and `IPSRST3`. Important symbols include both register-offset selectors (`NPCM7XX_RESET_IPSRST*`) and per-register bit indices like `NPCM7XX_RESET_FIU3` or `NPCM7XX_RESET_PCIE_RC`. Dependencies/integration: DTS must pair the correct reset-module register with a bit index; the header does not flatten them into one namespace. Risks/study notes: reuse of small integers across modules is intentional, so callers must keep the bank context.
