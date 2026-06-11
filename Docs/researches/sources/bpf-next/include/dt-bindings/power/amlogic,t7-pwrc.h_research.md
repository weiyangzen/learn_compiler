# Research: sources/bpf-next/include/dt-bindings/power/amlogic,t7-pwrc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/amlogic,t7-pwrc.h`
Purpose: Amlogic T7 power-domain IDs. Important symbols: many CPU-adjacent, multimedia, NNA, DDR/DMC/NOC/NIC, DSI/eDP/SPICC, and audio domains. Dependencies: none. Integration: DTS power phandles use these IDs. Risks/study: `PWRC_T7_GDC_ID` and `PWRC_T7_CVE_ID` both map to `18`, so that is an intentional alias or a binding quirk that consumers must treat carefully.
