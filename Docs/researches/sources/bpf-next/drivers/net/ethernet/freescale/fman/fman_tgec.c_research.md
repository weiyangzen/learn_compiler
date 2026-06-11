# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_tgec.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_tgec.c`
Purpose: 10G Ethernet MAC implementation for FMan (`tGEC`/`XGEC`), covering MAC init, multicast hash programming, exception dispatch, phylink hooks, and limited runtime controls. Important symbols: `tgec_regs` register map, `tgec_cfg`, driver-private `fman_mac`, exception-mask translation in `get_exception_flag()`, phylink ops `tgec_mac_ops`, and initialization entry `tgec_initialization()`. Dependencies/integration: plugs into generic `mac.c` via function-pointer table, uses FMan services for reset/max-frame/interrupt registration, and consumes hash-table helpers from `fman_mac.h`/`mac.h` APIs. Risks/study notes: `tgec_enable()`/`tgec_disable()` are effectively stubs, allmulti mode brute-force writes 512 hash entries, and multiple errata workarounds modify interrupt masks and TX IPG behavior based on FMan revision.
