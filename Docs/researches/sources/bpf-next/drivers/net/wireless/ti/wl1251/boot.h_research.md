# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.h`
Purpose: public declarations for wl1251 boot routines and init-loop timing constants.

Important symbols/configuration: exports soft reset, init sequence, firmware run, interrupt enable, and top-level boot entry; `INIT_LOOP` and `INIT_LOOP_DELAY` parameterize firmware-init polling in `boot.c`.

Dependencies: `wl1251.h`.

Integration role: small interface header used by the rest of the wl1251 core during startup.

Risks: timing constants are part of boot robustness and can affect hardware bring-up behavior.

Study notes: mainly useful as the public summary of boot entry points.
