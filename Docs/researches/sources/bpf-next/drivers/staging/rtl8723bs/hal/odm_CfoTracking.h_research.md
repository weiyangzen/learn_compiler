# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_CfoTracking.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_CfoTracking.h`
Header for CFO tracking thresholds and state. It defines `CFO_TH_XTAL_HIGH`, `CFO_TH_XTAL_LOW`, `CFO_TH_ATC`, `struct cfo_tracking`, and prototypes for reset/init/run/parsing functions. Integration role: small contract shared by `odm.c`, `odm_HWConfig.c`, and this module. Study note: `packetCount`/`packetCount_pre` gate watchdog-side work, so packet-path parsing must run for the algorithm to move.
