# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.h

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.h`
- Purpose: PTP register definitions, timing constants, and helper macros for the Hellcreek PTP implementation.
- Important symbols/config:
  slow-adjust constants `MAX_NS_PER_STEP`, `MAX_SLOW_OFFSET_ADJ`, overflow cadence `HELLCREEK_OVERFLOW_PERIOD`, register offsets such as `PR_SETTINGS_C`, `PR_CLOCK_*`, and LED status bits.
  Container helpers `ptp_to_hellcreek`, `dw_overflow_to_hellcreek`, and `led_to_hellcreek`.
- Dependencies: included by both PTP and hwtstamp source files.
- Integration role: hardware contract for the PTP/timestamp subsystem.
- Risks: none beyond the general risk of tightly packed register programming constants; incorrect use would directly affect clock behavior.
- Study notes: combine this with `hellcreek_ptp.c` when tracing adjust/set/get flows.
