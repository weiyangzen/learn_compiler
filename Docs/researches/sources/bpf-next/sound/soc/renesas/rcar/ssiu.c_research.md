# Research: sources/bpf-next/sound/soc/renesas/rcar/ssiu.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/ssiu.c`
- Purpose: SSIU/busif companion for SSI, handling busif enablement, TDM mode programming, pin-sharing/multi-SSI synchronization bits, HDMI selection, and BUSIF error status/interrupt control.
- Important symbols/config: `struct rsnd_ssiu` stores per-busif status plus derived `id`/`id_sub`; generation-specific `gen2_id/gen3_id/gen4_id` tables map linear probe order to SSI/busif coordinates; `rsnd_ssiu_init_gen2()` sets `SSI_MODE*`, per-busif `ADINR/MODE/DALIGN`, and HDMI routing; `rsnd_ssiu_busif_err_status_clear()` is consumed by SSI interrupt handling.
- Dependencies/integration/risks: depends on SSI topology from `ssi.c`, core TDM flags, register mapping from `gen.c`, and DMA channels for busif-backed transfers. Risks: ID derivation is table-driven and fragile, compatibility mode silently invents BUSIF0 connections when no `rcar_sound,ssiu` DT node exists, and several paths special-case SSI0/SSI9/Gen4.
