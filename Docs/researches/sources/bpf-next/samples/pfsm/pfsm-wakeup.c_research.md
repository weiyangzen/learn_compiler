# Research: sources/bpf-next/samples/pfsm/pfsm-wakeup.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pfsm/pfsm-wakeup.c`
- Purpose: sample application that arms three PMIC PFSM devices into retention state, sets an RTC alarm, and lets the alarm drive wakeup/state transition.
- Key symbols: hardcoded device nodes `RTC_A`, `PMIC_A/B/C`; `RTC_RD_TIME`, `RTC_ALM_SET`, and `RTC_AIE_ON/OFF`; `PMIC_SET_RETENTION_STATE` and `PMIC_SET_ACTIVE_STATE`.
- Dependencies/integration: depends on `linux/rtc.h` and `linux/tps6594_pfsm.h`, plus a platform with those device nodes.
- Risks/study notes: configuration is platform-specific and hardcoded; time rollover handling only adjusts seconds/minutes/hours, not day/month/year.
