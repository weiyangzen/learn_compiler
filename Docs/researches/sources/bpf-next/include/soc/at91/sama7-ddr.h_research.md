# Research: sources/bpf-next/include/soc/at91/sama7-ddr.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/at91/sama7-ddr.h`
Register-definition header for SAMA7 DDR3 PHY and UDDRC. It provides offsets and bit masks for PHY init/status/DLL/power-down signals and controller power/self-refresh/software-programming state (`UDDRC_STAT`, `PWRCTL`, `SWCTRL`, `SWSTAT`, `PCTRL_n`).

Integration role is modern DDR bring-up and low-power sequencing for SAMA7. Risks are dual-block coordination: callers must program PHY and controller consistently and respect status handshakes (`PGSR_IDONE`, `SW_DONE_ACK`). Study note: this header captures sequencing landmarks rather than complete controller programming.
